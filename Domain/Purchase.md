# Purchase Domain

## 개요

Purchase는 제품의 구매와 입고 프로세스를 관리하는 도메인입니다. 발주, 입고, 미지급금 관리 등 구매와 관련된 전체 프로세스를 담당합니다.

## 핵심 개념

### Order (발주)

공급사에 대한 제품 발주를 관리합니다.

#### 속성

- 필수 속성

  - code: 발주번호
  - tradingPartyId: 공급사 ID (거래 계정)
  - staffId: 발주자 ID
  - status: 발주상태
  - totalAmount: 총 금액
  - createdAt: 생성일시
  - updatedAt: 수정일시

- 선택 속성
  - expectedDeliveryAt: 납기 예정일
  - note: 비고

#### 상태

- DRAFT: 작성중
- CONFIRMED: 확정됨
- COMPLETED: 입고완료
- CANCELLED: 취소됨

### OrderItem (발주 항목)

발주에 포함된 개별 제품 항목입니다.

#### 속성

- 필수 속성
  - orderId: 발주 ID
  - productId: 제품 ID
  - productName: 제품명
  - quantity: 수량
  - unitPrice: 단가
  - amount: 금액

### Receive (입고)

제품의 입고를 관리합니다.

#### 속성

- 필수 속성

  - code: 입고번호
  - tradingPartyId: 공급사 ID (거래 계정)
  - staffId: 입고담당자 ID
  - status: 입고상태
  - createdAt: 생성일시
  - updatedAt: 수정일시

- 선택 속성
  - orderId: 발주 ID
  - priceWithVat: 입고가(포함가)
  - priceWithoutVat: 입고가(별도가)
  - totalAmount: 총 금액
  - note: 비고

#### 상태

- PENDING: 수량만 입고됨
- COMPLETED: 가격입력 완료
- CANCELLED: 취소됨

### ReceiveItem (입고 항목)

입고된 개별 제품 항목입니다.

#### 속성

- 필수 속성

  - receiveId: 입고 ID
  - productId: 제품 ID
  - productName: 제품명
  - quantity: 수량
  - location: 입고 위치

- 선택 속성
  - orderItemId: 발주항목 ID
  - unitPriceWithVat: 입고단가(포함가)
  - unitPriceWithoutVat: 입고단가(별도가)
  - amount: 금액

## 비즈니스 규칙

1. 발주 관리

   - 최소 1개 이상의 제품 포함 필요
   - 입고가 시작된 발주는 취소 불가

2. 입고 관리

   - 입고 시 재고 수량 자동 증가
   - 발주 기반 입고 시 입고 완료 처리되면 발주 상태 자동 업데이트
   - 가격 입력 완료 시 미지급금 자동 등록
   - PENDING 상태에서는 수량만 입고 처리
   - 가격 입력 시 부가세율(10%) 기준 금액 검증

3. 마감 관리
   - 당일 발생한 PENDING 건은 당일 처리 필수 (특정 시간 이후 건은 익일 처리 가능)
   - 월말 마감 전 모든 PENDING 건 처리 필수

## 도메인 이벤트

- OrderCreated: 발주 생성
- OrderConfirmed: 발주 확정
- OrderCancelled: 발주 취소
- OrderCompleted: 발주 완료
- ReceiveCreated: 입고 등록 (수량)
- ReceivePriceUpdated: 입고 가격 갱신
- ReceiveCompleted: 입고 완료

## Audit

### 주요 감사 항목

1. 발주 관리

   - 발주 생성/수정/취소
   - 상태 변경

2. 입고 관리
   - 수량 입고
   - 가격 입력
   - 상태 변경

### 감사 로그 보관

- 발주 정보: 5년
- 입고 정보: 5년

## Notification

### 알림 발생 조건

1. PENDING 관련

   - PENDING 상태로 N시간 경과 시
     - 중요도: HIGH
     - 수신자: INVENTORY_MANAGER
   - 일일 마감 시간 N시간 전 미처리 건 존재 시
     - 중요도: HIGH
     - 수신자: INVENTORY_MANAGER
   - 월말 마감 전 미처리 건 존재 시
     - 중요도: CRITICAL
     - 수신자: INVENTORY_MANAGER, PURCHASE_MANAGER

2. 일일 현황
   - PENDING 현황 일일 리포트
     - 중요도: MEDIUM
     - 수신자: INVENTORY_MANAGER

## 유스케이스

### 발주 관리

1. 발주서 작성

   - 공급사 선택
   - 제품 정보 확인
   - 발주서 생성
   - OrderCreated 이벤트 발행

2. 발주 확정

   - 수량/금액 확인
   - 발주 확정 처리
   - OrderConfirmed 이벤트 발행

3. 발주 취소
   - 취소 가능 여부 확인
   - 발주 취소 처리
   - OrderCancelled 이벤트 발행

### 입고 관리

1. 수량 입고 등록 (1단계)

   - 공급사 선택
   - 제품 정보 확인
   - 수량 입력
   - PENDING 상태로 입고 등록
   - 재고 증가 처리
   - ReceiveCreated 이벤트 발행

2. 가격 입력 처리 (2단계)

   - PENDING 상태 입고 건 조회
   - 영수증 기반 가격 정보 입력
   - 금액 검증 (부가세 포함/제외)
   - 상태 COMPLETED로 변경
   - 미지급금 등록
   - ReceiveCompleted 이벤트 발행

3. 발주 기반 입고 등록
   - 발주 정보 확인
   - 수량 입고 처리 (1단계)
   - 발주 가격 기반 자동 가격 입력 (2단계)
   - ReceiveCompleted 이벤트 발행

### 조회

1. 발주 현황 조회

   - 공급사별 발주 현황
   - 상태별 발주 목록
   - 기간별 발주 내역

2. 입고 현황 조회
   - 일자별 입고 현황
   - 공급사별 입고 현황
   - PENDING 상태 입고 목록
   - 발주 기반 입고 현황
   - 직접 입고 현황

## 성능 요구사항

- 발주서 등록: 1초 이내
- 입고 처리: 1초 이내
- 현황 조회: 1초 이내

## 데이터 정책

- 발주 정보: 5년 보관
- 입고 정보: 5년 보관
