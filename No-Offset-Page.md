# 무한스크롤 타입을 사용하기
데이터를 조회할 때 db 부하로 속도지연 및 메모리 부족으로 모든 데이터를 조회할수 없습니다.  
일반적으로 size를 지정해서 데이터를 불러오는데 해당 앱에서는 무한스크롤 타입을 사용하려 합니다.  
무한 스크롤 타입은 content와 다음 지점을 알려주는 nextCursor로 이뤄 집니다.  
다음 지점을 부르기 위해서는 nextCursor를 API 호출시 사용합니다.  
다음 데이터 **값이 없는경우 nextCursor는 주어지지 않습니다.**  

```java
public record SliceContent<T>(List<T> content, String nextCursor) {
}
```

# No Offset 쿼리로 페이징 속도 개선
### Offset 방식의 문제점
일반적으로 SQL에서 페이징을 구현할 때 OFFSET과 LIMIT을 사용합니다. 예를 들어, 다음과 같이 쿼리를 작성할 수 있습니다  
``` sql
SELECT * FROM news_feed ORDER BY id DESC LIMIT 10 OFFSET 100;
```
이 쿼리는 100번째 레코드부터 10개를 조회합니다. 하지만 OFFSET을 사용하면 데이터베이스가 처음부터 OFFSET 만큼의 레코드를 건너뛰고 나서  
원하는 데이터를 조회해야 하므로, 데이터가 많아질수록 조회 속도가 느려집니다. 즉, 페이지가 깊어질수록 성능이 떨어진다는 단점이 있습니다.  
### No Offset 기법  
No Offset 기법에서는 OFFSET을 사용하지 않고, WHERE 절에서 인덱스를 효율적으로 활용하여 이전 페이지의 마지막 항목을 기준으로 다음 페이지를 조회합니다.   
이렇게 하면 데이터베이스는 이미 정렬된 인덱스를 활용하여 성능이 일정하게 유지될 수 있습니다.
```java
    @Query("SELECT * FROM news_feed WHERE status = :status AND news_feed_id < :id ORDER BY id DESC LIMIT :size")
    List<NewsFeed> findAllByStatusOrderIdDesc(String status, Long id, int size);
```

[향로님 블로그 참조](https://jojoldu.tistory.com/528)