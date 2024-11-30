# Staff Domain

## 개요

Staff는 시스템을 사용하는 직원을 관리하는 도메인입니다. 직원의 기본 정보, 권한 관리, 작업 이력을 관리하며, 알림 설정을 포함합니다.

## 핵심 개념

### Staff (직원)

시스템을 사용하는 직원 정보를 관리합니다.

#### 속성

- 필수 속성

  - code: 직원 코드
  - name: 이름
  - phone: 전화번호
  - roles: 권한 목록
  - status: 상태
  - createdAt: 생성일시
  - updatedAt: 수정일시

- 선택 속성
  - email: 이메일
  - birthday: 생년월일
  - address: 주소
  - notificationSettings: 알림 설정
  - note: 비고

#### 상태

- ACTIVE: 재직
- INACTIVE: 퇴사

### Role (권한)

직원의 시스템 사용 권한을 관리합니다.

#### 속성

- 필수 속성

  - code: 권한 코드
  - name: 권한명
  - createdAt: 생성일시
  - updatedAt: 수정일시

- 선택 속성
  - description: 설명

#### 기본 권한

- ADMIN: 시스템 관리자
- SALES_MANAGER: 판매 관리자
- SALES_STAFF: 판매 담당자
- INVENTORY_MANAGER: 재고 관리자
- INVENTORY_STAFF: 재고 담당자
- PURCHASE_MANAGER: 구매 관리자
- PURCHASE_STAFF: 구매 담당자
- ACCOUNT_MANAGER: 회계 관리자
- ACCOUNT_STAFF: 회계 담당자

### NotificationSetting (알림 설정)

직원별 알림 수신 설정을 관리합니다.

#### 속성

- 필수 속성
  - staffId: 직원 ID
  - notificationType: 알림 유형
  - enabled: 수신 여부
  - channels: 수신 채널 목록

#### 수신 채널

- EMAIL: 이메일
- SMS: 문자메시지
- SYSTEM: 시스템 알림

### ActivityLog (작업 이력)

직원의 주요 작업 이력을 기록합니다.

#### 속성

- 필수 속성

  - staffId: 직원 ID
  - type: 작업 유형
  - action: 수행한 작업
  - occurredAt: 발생 시간
  - createdAt: 생성일시

- 선택 속성
  - detail: 상세 내용
  - note: 비고

#### 작업 유형

- SALE: 판매 관련
- INVENTORY: 재고 관련
- PURCHASE: 구매 관련
- ACCOUNT: 회계 관련
- MASTER: 기준 정보 관련
- SYSTEM: 시스템 관련

## 비즈니스 규칙

1. 직원 관리

   - 직원 코드는 중복될 수 없음
   - 전화번호는 중복될 수 없음
   - 최소 하나 이상의 권한을 가져야 함

2. 권한 관리

   - 권한 코드는 중복될 수 없음
   - 권한 삭제 시 해당 권한을 가진 직원이 없어야 함

3. 알림 설정

   - 역할별 필수 알림은 비활성화 불가
   - 최소 한 개 이상의 수신 채널 필요

4. 작업 이력
   - 모든 주요 작업은 이력이 기록되어야 함
   - 작업 이력은 수정/삭제 불가

## 도메인 이벤트

- StaffCreated: 직원 등록
- StaffUpdated: 직원 정보 수정
- StaffStatusChanged: 직원 상태 변경
- RoleAssigned: 권한 할당
- RoleRemoved: 권한 제거
- NotificationSettingChanged: 알림 설정 변경
- ActivityLogged: 작업 이력 기록

## Audit

### 주요 감사 항목

1. 직원 관리

   - 직원 정보 변경
   - 상태 변경
   - 권한 변경

2. 알림 설정
   - 설정 변경

### 감사 로그 보관

- 직원 정보 변경: 5년
- 권한 변경: 5년
- 작업 이력: 3년

## Notification

### 알림 발생 조건

1. 권한 관련

   - 권한 변경 시
     - 중요도: HIGH
     - 수신자: ADMIN, 해당 직원

2. 상태 변경
   - 직원 상태 변경 시
     - 중요도: HIGH
     - 수신자: ADMIN

## 유스케이스

### 직원 관리

1. 직원 등록

   - 직원 정보 검증
   - 기본 권한 설정
   - 알림 설정 초기화
   - StaffCreated 이벤트 발행

2. 직원 정보 수정

   - 수정 가능 항목 검증
   - 정보 업데이트
   - StaffUpdated 이벤트 발행

3. 직원 상태 변경
   - 상태 변경 가능 여부 확인
   - 상태 변경
   - StaffStatusChanged 이벤트 발행

### 권한 관리

1. 권한 할당

   - 권한 유효성 검증
   - 권한 할당
   - RoleAssigned 이벤트 발행

2. 권한 제거
   - 필수 권한 여부 확인
   - 권한 제거
   - RoleRemoved 이벤트 발행

### 알림 설정

1. 알림 설정 변경
   - 필수 알림 여부 확인
   - 설정 변경
   - NotificationSettingChanged 이벤트 발행

### 조회

1. 직원 조회

   - 코드/이름/전화번호로 검색
   - 권한별 필터링
   - 상태별 필터링
   - 페이징 처리

2. 권한별 직원 조회

   - 권한별 직원 목록
   - 상태별 필터링

3. 작업 이력 조회
   - 직원별 이력 조회
   - 작업 유형별 조회
   - 기간별 조회

## 성능 요구사항

- 직원 조회: 0.5초 이내
- 직원 등록/수정: 1초 이내
- 이력 조회: 1초 이내

## 데이터 정책

- 직원 정보: 영구 보관
- 권한 정보: 영구 보관
- 작업 이력: 3년 보관
- 알림 설정: 직원 정보와 함께 보관
