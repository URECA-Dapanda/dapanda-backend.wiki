# ✅ Git 컨벤션 가이드 (Commit / PR / Issue)
> 협업 효율을 높이고 일관된 작업 기록을 남기기 위해 아래와 같은 Git 컨벤션을 따릅니다.

## 🧷 이슈 작성 규칙
- 이슈 제목 형식: `[DP-번호] 팝업 조회 API 개발 (번호는 자동으로 붙음 → 내용만 작성)`
- 이슈 내용에는 다음을 포함합니다:
  - 작업 목적 및 배경
  - 작업 상세 내용 (To-do list)
  - 예상 결과물

## 🌿 브랜치 네이밍 규칙
> 브랜치는 이슈 번호 기반으로 생성합니다.
- 기능 개발: feat/DP-103-popup-api
- 버그 수정: fix/DP-108-date-bug
- 리팩토링: refactor/DP-110-dto-structure
- 기타 작업: chore/DP-115-rename-fields

## ✅ 커밋 메시지 작성 규칙
> 커밋 메시지는 다음 형식을 따릅니다: `타입: [DP-지라 이슈번호] 타입: 작업 내용 #깃허브 이슈번호`

ex) [DP-102] feat: 팝업스토어 조회 API 구현 #46

구성 설명:
- **타입**: feat / fix / refactor 등 (아래 참고)
- **[DP-번호]**: 작업 이슈 또는 브랜치 번호
- **작업 내용**: 실제 수행한 작업에 대한 간결한 설명
- **#번호**: 연결할 이슈 또는 PR 번호

💡 위와 같이 작성하면 PR 타임라인에 ✨ 한 줄 요약으로 표시되고, 자동으로 이슈와 연결됩니다.

### 📌 커밋 태그 종류

태그 | 설명
-- | --
feat | 새로운 기능 추가
fix | 버그 수정
refactor | 리팩토링 (기능 변화 없음)
docs | 문서 또는 주석 작업
test | 테스트 코드 추가 및 수정
chore | 기타 작업 (빌드, 설정 등)
style | CSS / 스타일 수정
delete | 기능 또는 코드 삭제
move | 파일 또는 코드 이동
update | 기존 기능 개선 또는 확장


## 🔁 Pull Request (PR) 작성 규칙
> PR 제목은 커밋 메시지 형식을 따릅니다: `[DP-이슈번호] 타입: 작업 내용 #이슈번호`

ex) [DP-77] feat: 로그인 기능 구현 #23

- PR은 반드시 코드 리뷰 후 <code>Approve</code> 받은 뒤 merge합니다.
<li><code>main</code>, <code>dev</code> 브랜치에는 직접 push 하지 않고, PR을 통해서만 병합합니다.</li>
<li>PR에는 관련 이슈를 <code>#번호</code> 형태로 연결해 주세요.</li>
<li>모든 작업은 해당 이슈에서 시작하여, 브랜치를 따서 작업합니다.</li>
</ul>
`.github/PULL_REQUEST_TEMPLATE.md`

```
<pre><code class="language-markdown">## 📌 작업 개요

&lt;!-- 어떤 기능/버그를 작업했는지 간단히 설명해주세요 --&gt;
- 

## ✨ 기타 참고 사항

&lt;!-- 리뷰어가 참고해야 할 사항이나, 보완 예정인 내용이 있다면 작성해주세요 --&gt;
- 

## 🔗 관련 이슈

&lt;!-- 해당 PR이 어떤 이슈와 연결되는지 명시해주세요 --&gt;

- close #

## ✅ 체크리스트

- PR 템플릿에 맞추어 작성했나요?
- PR에 적절한 라벨을 선택했나요?
- Jira 티켓 아이디가 PR 제목과또는 커밋 메시지에 포함되어 있나요?
- 변경 내용에 대한 테스트를 진행했나요?
- `application.yml` 파일을 수정했다면, Notion에 업로드 및 공유했나요?
- 로컬 서버에서 정상 동작을 확인했나요?
- 불필요한 코드는 삭제했나요?
</code></pre>
```
## 🤝 협업을 위한 Git 규칙 요약
- 항상 이슈 → 브랜치 생성 → PR → 리뷰 → Merge</strong> 흐름을 따릅니다.
- 커밋 메시지는 <strong>명확하고 의미 있게 작성</strong>합니다.
- ❌ <code>fix: 수정함</code>, <code>chore: 작업</code> ← 지양</li>
- ✅ <code>fix: EVER-101 응답값에 status 추가 #55</code></li>
- PR과 이슈 제목, 커밋 메시지의 형식을 통일해 팀원 간 이력을 쉽게 파악할 수 있도록 합니다.

**Merge하기 전에 꼭 작업 브랜치에 Develop 먼저 머지하기**
```
# PR을 생성한 상태 || 작업 완료 후 PR 생성하기 전
git checkout develop
git pull
git checkout {작업한 브랜치}
git merge develop

# Conflict 해결
git push
```

---

# ✅ Code Convention

## 공통
- 파일 마지막줄 개행
- 클래스/메서드 시작 후, return문 전에 개행

## 변수명, 클래스명
- repository save 결과 받을 때, saved + 엔티티 ex) savedUser
- repository 복수 건 조회 시, s 붙여서 받기 ex) users
- 전체조회 결과 받을 때는 all + 엔티티 ex) allUser

## 메서드 네이밍 컨벤션
- 컨트롤러, 서비스
    - 생성할 때 : create
    - 조회할 때 : 컨트롤러에서는 get, 서비스는 find
    - 단건 조회 : get + 목적어 + by + 필드
    - 여러건 조회 : get + 목적어s + by + 필드
    - 전체 조회 : getAll + 목적어
    - 수정할 때 : update
    - 삭제할 때 : delete
    - 엔티티 변경감지 관련 메소드는 set 말고 행위 명시, ex) updateName(String name)

## 정적 팩토리 메서드
- 메서드 내부 :
    - 단순 Entity 생성 메서드(of, from) 경우 Builder를 이용해 생성한다.
    - Request/Response 경우 new를 이용해 생성한다.
    - 네이밍 :
        - 파라미터 1개 : from파라미터()
        - 파라미터 2개 이상 : of()
        - from(), of() 모두 오버로드

```java
**// 정적 팩토리 메서드 선언법

/* Entity */
@Builder(private)
	private Auth(Provider provider, AuthStatus status, Member member) {
		this.provider = provider;
		this.status = status;
		this.member = member;
	}

	public static Auth of(Provider provider, AuthStatus status, Member member) {
		return Auth.builder()
			.provider(provider)
			.status(status)
			.member(member)
			.build();
	}
	
/* Rquest/Response Dto */**
public record QuestionPostDetailResponse(
	Long questionPostId,
	String title,
	String content,
	List<String> imageUrls,
	int reward,
	String targetJobGroup,
	MemberInfo memberInfo
) {
	public static QuestionPostDetailResponse of(
		Long questionPostId,
		String title,
		String content,
		List<String> imageUrls,
		int reward,
		String targetJobGroup,
		Long memberId,
		String nickname,
		String memberJobGroup
	) {
		return new QuestionPostDetailResponse(
			questionPostId,
			title,
			content,
			imageUrls,
			reward,
			targetJobGroup,
			MemberInfo.of(memberId, nickname, memberJobGroup)
		);
	}
}
```

## DTO

- 컨트롤러 ↔ 서비스 계층 데이터 전달 시 사용
    - Record 클래스
    - 네이밍 → 동사 + 목적어 + request or response, ex) CreateMemberRequest
- Request, Response 패키지 나누기

```java
@Service
@Transactional
public class OrderService{
	public **SaveOrderResponse** order(**SaveOrderRequest** request){
		
	}
}
```

## 팩토리 메서드

```java
public static User of(final String name, final String email, final String provider){
        
        return User.builder()
                .name(name)
                .email(email)
                .provider(provider)
                .build();
    }
```

## API 네이밍

- 동사 들어가지 않기
- 언더 바(_) 안쓰기
- 계층 구분하기 (/)
- 소문자로 작성

## 코드 스타일

- 네이버 헥데이 자바 포메터
    - https://bestinu.tistory.com/64
- github commit 전
    - **src 디렉토리 클릭**
    - window : ctrl + alt + L
    - mac : command + option + l
        - 컨벤션 ? 위에 두개 체크하고 run하고 commit
        - 기능 단위 커밋하고 push
    - 포맷팅 적용된 파일은 style commit 추가 후 push~

## 예외처리 방식

### GeneralException

```java
@Getter
public class GlobalException extends RuntimeException {

	private final ResultCode resultCode;

	public GlobalException(ResultCode resultCode) {
		super(resultCode.getMessage());
		this.resultCode = resultCode;
	}
}

```

### Result Code

```java
Getter
@RequiredArgsConstructor
public enum ResultCode {

	SUCCESS(HttpStatus.OK, 0, "정상 처리 되었습니다."),

	private final HttpStatus status;
	private final int code;
	private final String message;
}
```

### 커스텀 예외 사용

```java
User user = userRepository.findById(userId)
	.orElseThrow(new GeneralException(ResultCode.USER_NOT_FOUND));
```

### CommonResponse

```java
@Getter
public class CommonResponse<T> {

	private final int code;
	private final String message;

	@JsonInclude(JsonInclude.Include.NON_EMPTY)
	private T data;

	public CommonResponse(ResultCode resultcode) {

		this.code = resultcode.getCode();
		this.message = resultcode.getMessage();
	}

	public CommonResponse(ResultCode resultCode, String validationMessage) {

		this.code = resultCode.getCode();
		this.message = resultCode.getMessage() + "(" + validationMessage + ")";
	}

	protected CommonResponse(ResultCode resultcode, T data) {

		this.code = resultcode.getCode();
		this.message = resultcode.getMessage();
		this.data = data;
	}

	public static <T> CommonResponse<T> success(T data) {

		return new CommonResponse<>(ResultCode.SUCCESS, data);
	}
}

```

### 예외 핸들링

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

	// GlobalException 발생 시 반환 형태
	@ExceptionHandler(GlobalException.class)
	public ResponseEntity<CommonResponse<Void>> handleException(GlobalException e) {

		return ResponseEntity.status(e.getResultCode().getStatus())
				.body(new CommonResponse<>(e.getResultCode()));
	}

	// Bean Validation 예외 핸들러
	@ExceptionHandler(MethodArgumentNotValidException.class)
	public ResponseEntity<CommonResponse<Void>> handleControllerValidationException(
			MethodArgumentNotValidException e) {

		String validationMessage = e.getBindingResult().getFieldErrors().stream()
				.findFirst()
				.map(fieldError -> fieldError.getField() + ": " + fieldError.getDefaultMessage())
				.orElse("잘못된 요청입니다.");

		return ResponseEntity.badRequest()
				.body(new CommonResponse<>(ResultCode.INVALID_PARAMETER, validationMessage));
	}
}

```

## 테스트 코드

```java
src
 └── test
     └── java
         └── com.example.user.service
             └── UserServiceTest.java
```

- 테스트 폴더 구조는 프로덕션 코드 구조와 동일하게 맞추기

```java
@ExtendWith(MockitoExtension.class)
@DisplayName("서비스 테스트")
class UserServiceTest {

    @Nested
    class WhenUserExists {


        @Test
        void shouldReturnUser() { ... }
    }

    @Nested
    class WhenUserDoesNotExist {

        @Test
        void shouldThrowException() { ... }
    }
}
```

- `@Nested` 어노테이션 적극 활용하여 메서드마다 해피 케이스/예외 케이스 묶을 것 → 관리 용이

```java
@Test
void givenValidUserId_whenFindById_thenReturnsUser() {

    // given
    User user = new User("alice", "alice@example.com");
    userRepository.save(user);

    // when
    User result = userService.findById(user.getId());

    // then
    assertThat(result.getName()).isEqualTo("alice");
}
```

- 테스트 구조 컨벤션은 BDD 스타일로 작성