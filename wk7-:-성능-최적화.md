하고 있는 프로젝트에 데이터가 들어가 잇어서 ~~ .. 서비스 기반으로 작성했습니다.

# #1: 좋아요 많은 순서의 아티클 조회
좋아요 수가 많은 인기 아티클 TOP 10을 조회하는 쿼리다. artletter, artletter_likes, writer 테이블을 조인해서 각 아티클의 좋아요 개수를 COUNT로 집계하고 있음.

```sql
EXPLAIN 
SELECT 
    a.letter_id,
    a.title,
    a.category,
    a.writer,
    w.writer_name,
    COUNT(al.artletter_likes_id) AS like_count
FROM artletter a
LEFT JOIN artletter_likes al ON a.letter_id = al.artletter_id
LEFT JOIN writer w ON a.writer_id = w.writer_id
WHERE a.deleted_at IS NULL
GROUP BY a.letter_id, a.title, a.category, a.writer, w.writer_name
ORDER BY like_count DESC
LIMIT 10;
```

여기서 type=ALL (풀 스캔), Extra=Using temporary; Using filesort 이렇게 되어있다. 비효율적이다 !! 
- **0.4252초**

## 최적화
통계 테이블과 좋아요, 스크랩 트리거를 추가했다.
좋아요나 스크랩이 추가/삭제될 때마다 트리거로 artletter_stats 테이블에 자동으로 카운트를 업데이트하게 만들어서, 매번 COUNT 계산 안하고 미리 계산된 값을 바로 조회하도록 바꿈.

```sql
-- deleted_at 인덱스 추가
CREATE INDEX idx_artletter_deleted_at 
ON artletter(deleted_at);

-- 통계 테이블 생성
CREATE TABLE IF NOT EXISTS artletter_stats (
    letter_id BIGINT PRIMARY KEY,
    like_count INT DEFAULT 0,
    scrap_count INT DEFAULT 0,
    view_count INT DEFAULT 0,
    updated_at DATETIME(6),
    FOREIGN KEY (letter_id) REFERENCES artletter(letter_id) ON DELETE CASCADE,
    INDEX idx_like_count (like_count DESC),
    INDEX idx_updated (updated_at)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

-- 기존 데이터로 통계 초기화
INSERT INTO artletter_stats (letter_id, like_count, scrap_count, updated_at)
SELECT 
    a.letter_id,
    COUNT(DISTINCT al.artletter_likes_id) AS like_count,
    COUNT(DISTINCT s.scrap_id) AS scrap_count,
    NOW(6)
FROM artletter a
LEFT JOIN artletter_likes al ON a.letter_id = al.artletter_id
LEFT JOIN scrap s ON a.letter_id = s.letter_id
GROUP BY a.letter_id
ON DUPLICATE KEY UPDATE
    like_count = VALUES(like_count),
    scrap_count = VALUES(scrap_count),
    updated_at = VALUES(updated_at);

-- 좋아요 트리거 생성
DROP TRIGGER IF EXISTS after_artletter_like_insert//
CREATE TRIGGER after_artletter_like_insert
AFTER INSERT ON artletter_likes
FOR EACH ROW
BEGIN
    INSERT INTO artletter_stats (letter_id, like_count, updated_at)
    VALUES (NEW.artletter_id, 1, NOW(6))
    ON DUPLICATE KEY UPDATE 
        like_count = like_count + 1,
        updated_at = NOW(6);
END//

DROP TRIGGER IF EXISTS after_artletter_like_delete//
CREATE TRIGGER after_artletter_like_delete
AFTER DELETE ON artletter_likes
FOR EACH ROW
BEGIN
    UPDATE artletter_stats
    SET like_count = GREATEST(like_count - 1, 0),
        updated_at = NOW(6)
    WHERE letter_id = OLD.artletter_id;
END//

-- 스크랩 트리거 생성
DROP TRIGGER IF EXISTS after_scrap_insert//
CREATE TRIGGER after_scrap_insert
AFTER INSERT ON scrap
FOR EACH ROW
BEGIN
    INSERT INTO artletter_stats (letter_id, scrap_count, updated_at)
    VALUES (NEW.letter_id, 1, NOW(6))
    ON DUPLICATE KEY UPDATE 
        scrap_count = scrap_count + 1,
        updated_at = NOW(6);
END//

DROP TRIGGER IF EXISTS after_scrap_delete//
CREATE TRIGGER after_scrap_delete
AFTER DELETE ON scrap
FOR EACH ROW
BEGIN
    UPDATE artletter_stats
    SET scrap_count = GREATEST(scrap_count - 1, 0),
        updated_at = NOW(6)
    WHERE letter_id = OLD.letter_id;
END//

```
## 테스트
```sql
EXPLAIN
SELECT
    a.letter_id,
    a.title,
    a.category,
    a.writer,
    w.writer_name,
    COALESCE(s.like_count, 0) AS like_count
FROM artletter a
         LEFT JOIN writer w ON a.writer_id = w.writer_id
         LEFT JOIN artletter_stats s ON a.letter_id = s.letter_id
WHERE a.deleted_at IS NULL
ORDER BY s.like_count DESC, a.created_at DESC
LIMIT 10;
```
- 했더니 0.420초 나왓다 별의미없는듯... .. 레터수가 많이 없어서 그런것 같기도 하다


# #2: 버블 제목/내용 검색
회원의 버블을 제목이나 내용에서 '메모'라는 키워드로 검색하는 쿼리임. LIKE %메모% 패턴으로 검색하고 있고, 버블에 연결된 라벨들도 같이 가져오기 위해 GROUP_CONCAT 사용.

```sql
EXPLAIN
SELECT
    b.bubble_id,
    b.title,
    b.content,
    b.created_at,
    GROUP_CONCAT(l.name) AS labels
FROM bubble b
         LEFT JOIN bubble_label bl ON b.bubble_id = bl.bubble_id
         LEFT JOIN label l ON bl.label_id = l.label_id
WHERE b.member_id = 85
  AND b.is_deleted = 0
  AND (b.title LIKE '%메모%' OR b.content LIKE '%메모%')
GROUP BY b.bubble_id, b.title, b.content, b.created_at
ORDER BY b.created_at DESC
LIMIT 20;
```

Using **where**; Using temporary; Using filesort 이렇게 되어있어서 인덱스를 사용 불가능하다 !! 
LIKE '%메모%' 처럼 앞에 %가 붙으면 인덱스를 못 타서 전체 테이블을 다 스캔해야 함. 거기다 OR 조건이라 더 느림.
- 실행시간 0.4125초

## 최적화
```sql
CREATE FULLTEXT INDEX idx_bubble_fulltext
    ON bubble(title, content)
    WITH PARSER ngram;
```
- FULLTEXT 인덱스 추가햇다. 한글 검색을 위해 ngram 파서를 사용해서 전문 검색이 가능하도록 만듦. LIKE 패턴보다 훨씬 빠른 검색이 가능할거라 예상했음.

## 테스트
```sql

SET @start_time = NOW(6);

SELECT 
    b.bubble_id,
    b.title,
    LEFT(b.content, 100) AS content_preview,
    b.created_at,
    GROUP_CONCAT(l.name) AS labels,
    MATCH(b.title, b.content) AGAINST('메모' IN BOOLEAN MODE) AS relevance
FROM bubble b
LEFT JOIN bubble_label bl ON b.bubble_id = bl.bubble_id
LEFT JOIN label l ON bl.label_id = l.label_id
WHERE b.member_id = 1
  AND b.is_deleted = 0
  AND MATCH(b.title, b.content) AGAINST('메모' IN BOOLEAN MODE)
GROUP BY b.bubble_id, b.title, b.content, b.created_at
ORDER BY relevance DESC, b.created_at DESC
LIMIT 20;

SET @end_time = NOW(6);
SELECT CONCAT('최적화 후 실행 시간: ', 
    TIMESTAMPDIFF(MICROSECOND, @start_time, @end_time) / 1000000, 
    '초') AS test4_optimized_time;
```
- 했더니 0.4075초 나오더라 .. ^^

# #3: 회원 아티클 추천
회원의 관심 키워드나 카테고리를 기반으로 아티클을 추천해주는 쿼리다. member_keyword 테이블에서 회원이 선택한 키워드를 가져와서, 그 키워드나 카테고리와 일치하는 아티클들을 찾음. IN 절에 서브쿼리 2개가 들어가있어서 복잡하다.

```sql
EXPLAIN
SELECT DISTINCT
    a.letter_id,
    a.title,
    a.category,
    a.thumbnail,
    w.writer_name
FROM artletter a
         LEFT JOIN writer w ON a.writer_id = w.writer_id
WHERE a.deleted_at IS NULL
  AND (
    a.keyword IN (
        SELECT k.name
        FROM member_keyword mk
                 JOIN keywords k ON mk.keyword_id = k.keyword_id
        WHERE mk.member_id = 85
    )
        OR a.category IN (
        SELECT k.category
        FROM member_keyword mk
                 JOIN keywords k ON mk.keyword_id = k.keyword_id
        WHERE mk.member_id = 1
    )
    )
ORDER BY a.created_at DESC
LIMIT 20;
```
- **0.4093초**

1,PRIMARY,a,,ALL
1,PRIMARY,w,,eq_ref
3,SUBQUERY,mk,,ref
3,SUBQUERY,k,,eq_ref
2,SUBQUERY,mk,,ref
2,SUBQUERY,k,,eq_ref
이런식으로 서브쿼리가 여러개 껴서 성능 저하되는듯. 특히 OR 조건 때문에 서브쿼리가 각각 실행되고, DISTINCT로 중복 제거까지 해야해서 느림.


## 최적화

```sql
-- keyword와 category 인덱스 추가
CREATE INDEX idx_artletter_keyword 
ON artletter(keyword, deleted_at, created_at DESC);

CREATE INDEX idx_artletter_category_keyword 
ON artletter(category, keyword, deleted_at);

-- 추천 테이블 생성
CREATE TABLE IF NOT EXISTS member_recommendations (
    recommendation_id BIGINT AUTO_INCREMENT PRIMARY KEY,
    member_id BIGINT NOT NULL,
    letter_id BIGINT NOT NULL,
    relevance_score FLOAT NOT NULL DEFAULT 1.0,
    match_type ENUM('keyword', 'category', 'both') NOT NULL,
    created_at DATETIME(6) NOT NULL,
    expires_at DATETIME(6) NOT NULL,
    INDEX idx_member_score (member_id, relevance_score DESC),
    INDEX idx_member_created (member_id, created_at DESC),
    INDEX idx_expires (expires_at),
    UNIQUE KEY uq_member_letter (member_id, letter_id),
    FOREIGN KEY (member_id) REFERENCES member(member_id) ON DELETE CASCADE,
    FOREIGN KEY (letter_id) REFERENCES artletter(letter_id) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;

-- 추천 데이터 초기 생성 (샘플)
INSERT INTO member_recommendations (member_id, letter_id, relevance_score, match_type, created_at, expires_at)
SELECT DISTINCT
    mk.member_id,
    a.letter_id,
    CASE 
        WHEN a.keyword = k.name AND a.category = k.category THEN 3.0
        WHEN a.keyword = k.name THEN 2.0
        WHEN a.category = k.category THEN 1.0
        ELSE 0.5
    END AS relevance_score,
    CASE 
        WHEN a.keyword = k.name AND a.category = k.category THEN 'both'
        WHEN a.keyword = k.name THEN 'keyword'
        WHEN a.category = k.category THEN 'category'
        ELSE 'category'
    END AS match_type,
    NOW(6) AS created_at,
    DATE_ADD(NOW(6), INTERVAL 7 DAY) AS expires_at
FROM member_keyword mk
INNER JOIN keywords k ON mk.keyword_id = k.keyword_id
INNER JOIN artletter a ON (a.keyword = k.name OR a.category = k.category)
WHERE a.deleted_at IS NULL
LIMIT 5000
ON DUPLICATE KEY UPDATE
    relevance_score = VALUES(relevance_score),
    updated_at = NOW(6);
```
추천 결과를 미리 계산해서 별도 테이블에 저장해두는 방식으로 변경. 배치 작업으로 주기적으로 추천 목록을 갱신하면 실시간 조회 시 서브쿼리 없이 바로 결과를 가져올 수 있을거라 생각함.

## 테스트 
```sql

SET @start_time = NOW(6);

SELECT 
    a.letter_id,
    a.title,
    a.category,
    a.thumbnail,
    w.writer_name,
    mr.relevance_score,
    mr.match_type
FROM member_recommendations mr
INNER JOIN artletter a ON mr.letter_id = a.letter_id
LEFT JOIN writer w ON a.writer_id = w.writer_id
WHERE mr.member_id = 1
  AND a.deleted_at IS NULL
  AND mr.expires_at > NOW()
ORDER BY mr.relevance_score DESC, mr.created_at DESC
LIMIT 20;

SET @end_time = NOW(6);
SELECT CONCAT('최적화 후 실행 시간: ', 
    TIMESTAMPDIFF(MICROSECOND, @start_time, @end_time) / 1000000, 
    '초') AS test5_optimized_time;
```
근데 더 느려졌는데 0.4141초로 .. ^^ 

왜????? 
데이터가 별로 없어서
혹은 추천테이블을 만들때 조인하면서 생긴 오버헤드 때문에 발생한다..

그리고 애초에 아트레터는 버퍼 풀에 올라가있어서 디스크 I/O를 거의 안탈거라 성능 개선에 의미가 있나 싶다!!!!!! 

하지만 실제 서비스에서는 효과가 좋을수도 잇다.. 대형 서비스 끝!!!