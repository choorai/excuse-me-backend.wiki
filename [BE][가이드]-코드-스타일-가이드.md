# back-end 코드 스타일 가이드
## 개요
팀 내 코드 스타일 가이드를 정해서 일관성 있는 코드를 과제마다 적용하는 것이 목적입니다.
<br>
<br>

# 정적 쿼리에 대해서는 QueryDSL을 쓰지 않는다.
## Good Case - 정적 쿼리에 대해 `@Query` 사용
```java
@Query("SELECT m FROM Members m WHERE m.status = 'active' AND name = :memberName")
Optional<Member> findByNameInActiveUser(@Param("memberName") String memberName);
```

## Good Case - 동적 쿼리에 대해 QueryDSL 사용
```java
public List<Member> findBy(SearchRequestDto request) {
    var query = selectFrom(member)
                   .where(...);
    query = Objects.isNotNull(request.getName()) ? query.where(member.name.contains(request.getName())) : query;
    query = Objects.isNotNull(request.getAge()) ? query.where(member.age.eq(request.getAge())) : query;

    return query...;
}
```

## Bad Case - 정적 쿼리에 대해 QueryDSL 사용
```java
public Optional<Member> findByNameInActiveUser(String memberName) {
    var query = selectFrom(member)
                   .where(member.name.eq(memberName));

    return query...;
}
```