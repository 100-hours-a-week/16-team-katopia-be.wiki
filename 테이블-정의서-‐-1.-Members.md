## 1. 테이블 설명

사용자 정보를 저장하는 테이블입니다.

카카오 소셜로그인을 통해 가입한 사용자의 계정 식별 정보 및 신체 프로필 정보를 저장합니다.

`members` 테이블은 게시글, 댓글, 투표, 알림 등 대부분의 도메인에서 `members.id`를 FK로 참조하는 서비스 전반의 기준 엔티티(Aggregate Root)입니다.

사용자 탈퇴 시에도 연관 데이터의 무결성을 유지하기 위해 소프트 삭제 + 익명화 전략을 사용합니다.

| 구분 | 정의 | 근거 |
| --- | --- | --- |
| 식별/비식별 관계 | 비식별 관계 | 하위 엔티티(posts, comments, votes 등)는 독립적인 생명주기를 가지며, 사용자 삭제 시에도 데이터 보존이 필요 |
| 식별키 | 대리키(id) | 이메일/소셜 ID는 변경 가능성이 있으므로 영구 식별자로 부적합 |
| JPA 대리키 | Y | 엔티티 그래프 전반에서 참조되며, 변경 가능한 도메인 키를 식별자로 사용하는 것은 부적절 |
| 연관관계 | members(1) : posts/comments/votes/notifications 등 (N) | 1명의 사용자는 여러 콘텐츠와 상호작용을 생성 |

## 2. 기능적 역할

- 인증 및 사용자 식별의 기준 엔티티
- 게시글/댓글/투표 등 콘텐츠의 소유 주체
- 팔로우/알림 등 사용자 간 상호작용의 기준
- 탈퇴 시 익명화를 통한 데이터 무결성 유지의 중심

## 3. 컬럼 정의

| No | 컬럼 | 타입 | 제약 | 설명 | 설계 근거 |
| --- | --- | --- | --- | --- | --- |
| 1 | id | BIGINT | pk | 사용자 식별자 | 대리키로 조인/인덱싱 안정성 확보. 도메인 값 변경과 무관 |
| 2 | email | VARCHAR(320) |  | 카카오 계정 이메일 | RFC 기준 최대 길이. 연락/표시 목적의 보조 식별자로 사용. 가입 기준은 소셜 식별자로 판단. 중복 닉네임 허용 및 이메일이 제공되지 않는 경우 허용. |
| 3 | nickname | VARCHAR(20) | unique, nn | 닉네임 | 탈퇴 시 `deleted_{id}`로 치환하여 UNIQUE 유지 + 재사용 허용 |
| 4 | oauth2_user_id | BIGINT | unique, nn | 소셜로그인 사용자 고유 ID | 로그인 식별 기준. 이메일 변경/미제공 리스크 회피 |
| 5 | profile_image_url | VARCHAR(1024) |  | 프로필 이미지 URL | AWS S3 키 최대 길이. 탈퇴 시 기본 이미지로 치환 |
| 6 | gender | ENUM('M', 'F') |  | 성별 | 허용값 제한으로 정합성 확보 |
| 7 | height | SMALLINT |  | 키(cm) | TINYINT 경계값 리스크 회피 |
| 8 | weight | SMALLINT |  | 몸무게(kg) | 키와 동일한 근거 |
| 9 | enable_realtime_notification | BOOLEAN |  | 실시간 알림 동의 | 알림 생성 시 즉시 참조가 필요하므로 members에 포함, 탈퇴 시 실시간 알림 해제(OFF) |
| 10 | created_at | DATETIME | nn | 생성일 | 감사/통계/약관 대응 |
| 11 | updated_at | DATETIME | nn | 수정일 | 프로필 변경 추적, 캐시 무효화/동기화 근거 |
| 12 | deleted_at | DATETIME |  | 탈퇴일 | 소프트 삭제 + 익명화 |
| 13 | terms_agreed_at | DATETIME |  | 약관 동의일 | 법적/감사 대응 |
| 14 | status | ENUM(’PENDING’, ‘ACTIVE’, ‘WITHDRAWN’) | nn | 가입 상태 | 가입 흐름(PENDING→ACTIVE→WITHDRAWN) 명확화 |

## 4. 인덱스 정의 및 근거

| 인덱스 정의 | 사용 근거 |
| --- | --- |
| `uk_members_oauth2_user_id (oauth2_user_id)` | [정합성] oauth2_user_id 중복 방지. [조회] `WHERE oauth2_user_id=?` 기반 사용자 조회 최적화. |
| `uk_members_nickname (nickname)` | [정합성] nickname 중복 방지. [조회] `WHERE nickname=?` 기반 사용자 검색/중복 검증 최적화. |

실시간 알림 대상 여부를 빠르게 판단하기 위한 커버링 인덱스 `covering_idx_members_notification_target (id, enable_realtime_notification)`는, 클러스터드 인덱스(PK)를 통해 단건 조회 시 `enable_realtime_notification` 컬럼만 읽는 것과 비교해 유의미한 성능 차이가 발생할지는 불확실하다. 따라서 초기 설계에서는 제외하고, 운영 단계에서 트래픽 및 다건 필터링 패턴 발생 여부를 기준으로 선택적으로 적용할 예정이다.

## 5. 향후 확장성 고려

| 확장 | 방안 |
| --- | --- |
| 멀티 소셜로그인 확장 | `member_social_accounts(member_id, provider, provider_user_id)` 테이블로 정규화 |
| 프로필 속성 확장 및 비공개 기능 추가 | 조회 빈도에 따라 부분 정규화 또는 필드 추가/유지 |
| 알림 설정 확장 | 현재는 실시간 알림 여부(`enable_realtime_notification`)만 존재하지만, 스타일 별 수신 동의나 야간 수신 동의 등이 추가될 경우 정규화를 통해 확장 가능 |
