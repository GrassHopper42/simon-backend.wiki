# Party Domain

## 개요

Party는 시스템의 모든 거래 주체를 관리하는 도메인입니다. 기본 정보와 거래 정보를 분리하여 관리하며, 거래처 간의 관계, 그룹, 가격정책을 관리합니다.

## 핵심 개념

### BaseParty (기본 거래처)

거래처의 기본 정보를 관리합니다.

#### 속성

- 필수 속성

  - code: 거래처 코드
  - name: 거래처명
  - type: 거래처 유형 (INDIVIDUAL/COMPANY)
  - phone: 전화번호
  - createdAt: 생성일시
  - updatedAt: 수정일시

- 선택 속성
  - alias: 별칭
  - address: 주소
  - email: 이메일
  - businessNumber: 사업자번호
  - businessType: 업종
  - note: 비고

### TradingParty (거래 거래처)

실제 거래에 사용되는 거래처 정보를 관리합니다.

#### 속성

- 필수 속성

  - basePartyId: 기본 거래처 ID
  - code: 거래 계정 코드
  - name: 거래 계정명
  - pricePolicy: 가격정책
  - priceType: 가격유형 (VAT_INCLUDED/VAT_EXCLUDED)
  - status: 상태 (ACTIVE/INACTIVE)
  - createdAt: 생성일시
  - updatedAt: 수정일시

- 선택 속성
  - description: 설명
  - note: 비고

### PricePolicy (가격정책)

거래처별 가격정책을 관리합니다.

#### 속성

- 필수 속성

  - code: 정책 코드
  - name: 정책명
  - type: 정책 유형
  - createdAt: 생성일시
  - updatedAt: 수정일시

- 선택 속성
  - description: 설명

### PartyRelation (거래처 관계)

거래처 간의 관계를 관리합니다.

#### 속성

- 필수 속성
  - sourcePartyId: 기준 거래처 ID (BaseParty)
  - targetPartyId: 대상 거래처 ID (BaseParty)
  - type: 관계 유형
  - createdAt: 생성일시

#### 관계 유형

- EMPLOYEE: 직원 관계

### PartyGroup (거래처 그룹)

거래처 그룹을 관리합니다.

#### 속성

- 필수 속성

  - code: 그룹 코드
  - name: 그룹명
  - createdAt: 생성일시
  - updatedAt: 수정일시

- 선택 속성
  - description: 설명

### PartyGroupMapping (그룹 매핑)

거래처와 그룹 간의 관계를 관리합니다.

#### 속성

- 필수 속성
  - groupId: 그룹 ID
  - tradingPartyId: 거래 거래처 ID
  - createdAt: 생성일시

## 비즈니스 규칙

1. 거래처 관리

   - BaseParty의 전화번호는 중복될 수 없음
   - 법인 유형의 거래처는 사업자번호가 필수
   - 사업자번호는 중복될 수 없음
   - TradingParty의 코드는 중복될 수 없음

2. 관계 관리

   - 순환 참조 불가
   - 동일한 관계는 중복 등록 불가

3. 그룹 관리

   - 그룹 코드는 중복될 수 없음
   - 동일 그룹에 같은 거래처 중복 등록 불가

4. 가격정책 관리
   - 정책 코드는 중복될 수 없음
   - TradingParty는 반드시 하나의 가격정책을 가져야 함

## 도메인 이벤트

- BasePartyCreated: 기본 거래처 생성
- BasePartyUpdated: 기본 거래처 정보 수정
- TradingPartyCreated: 거래 거래처 생성
- TradingPartyUpdated: 거래 거래처 정보 수정
- TradingPartyStatusChanged: 거래 거래처 상태 변경
- PricePolicyCreated: 가격정책 생성
- PricePolicyUpdated: 가격정책 수정
- PartyRelationCreated: 거래처 관계 생성
- GroupCreated: 그룹 생성
- GroupAssigned: 거래처 그룹 할당

## 유스케이스

### 거래처 관리

1. 신규 거래처 등록

   - 기본 정보 검증
   - BaseParty 생성
   - TradingParty 생성
   - 필요시 관계 정보 등록
   - 가격정책 설정

2. 거래 계정 추가

   - 기존 BaseParty 조회
   - 새로운 TradingParty 생성
   - 가격정책 정보 설정

3. 거래처 정보 수정

   - 기본 정보 수정 (BaseParty)
   - 거래 정보 수정 (TradingParty)

4. 거래처 상태 변경

   - TradingParty 상태 변경
   - 비활성화 시 미결 거래 확인

5. 직원 관계 등록
   - 개인(직원) BaseParty 조회
   - 법인 BaseParty 조회
   - 관계 정보 등록

### 정책 관리

1. 가격정책 등록

   - 정책 정보 검증
   - 정책 생성

2. 가격정책 수정

   - 정책 정보 수정
   - 영향 받는 거래처 확인

3. 거래처 가격정책 변경
   - 정책 변경 사유 확인
   - TradingParty 정책 정보 수정

### 조회

1. 거래처 통합 검색

   - 전화번호로 BaseParty 검색
   - 관계된 거래처 정보 조회
   - 각 거래처의 TradingParty 목록 조회
   - 그룹 정보 조회

2. 가격정책별 거래처 조회

   - 정책별 TradingParty 목록 조회
   - 거래처 기본 정보 조회

3. 거래처별 현황 조회
   - 거래처 기본 정보
   - 활성 거래 계정 목록
   - 적용 중인 가격정책
   - 소속 그룹 정보

## 성능 요구사항

- 거래처 조회: 0.5초 이내
- 거래처 등록/수정: 1초 이내
- 정책 조회: 0.5초 이내

## 데이터 정책

- 거래처 정보: 영구 보관
- 관계 정보: 영구 보관
- 그룹 정보: 영구 보관
- 가격정책 정보: 영구 보관
- 정책 변경 이력: 5년 보관
