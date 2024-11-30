# Payment Domain

## 개요

Payment는 판매와 구매에서 발생하는 결제 내역을 기록하고 관리하는 도메인입니다. 외부에서 처리된 결제의 기록, 환불 기록, 결제 수단 관리, 거래 내역 관리 등을 담당합니다.

## 핵심 개념

### Payment (결제)

거래에서 발생한 결제 내역을 기록합니다.

#### 속성

- 필수 속성

  - code: 결제번호
  - type: 결제유형 (SALE/PURCHASE)
  - tradingPartyId: 거래처 ID (거래 계정)
  - amount: 결제금액
  - method: 결제수단
  - status: 결제상태
  - paidAt: 실제 결제일시
  - createdAt: 기록일시
  - createdBy: 기록자
  - updatedAt: 수정일시

- 선택 속성
  - referenceId: 참조번호 (판매번호/발주번호)
  - note: 비고

#### 결제유형

- SALE: 판매 결제
- PURCHASE: 구매 결제

#### 결제수단

- CASH: 현금
- CARD: 카드
- BANK_TRANSFER: 계좌이체
- OTHERS: 기타(지역상품권, 포인트 등)

#### 상태

- COMPLETED: 완료
- CANCELLED: 취소
- REFUNDED: 환불

### Refund (환불)

결제에 대한 환불 내역을 기록합니다.

#### 속성

- 필수 속성
  - paymentId: 결제 ID
  - amount: 환불금액
  - refundedAt: 실제 환불일시
  - reason: 환불사유
  - createdAt: 기록일시
  - createdBy: 기록자

## 비즈니스 규칙

1. 결제 기록

   - 결제금액은 0보다 커야 함
   - 취소된 거래의 결제는 기록 불가
   - 결제 기록 시 거래처 잔액 반영 필요

2. 환불 기록
   - 완료 상태의 결제만 환불 기록 가능
   - 환불금액은 결제금액을 초과할 수 없음
   - 환불 기록 시 거래처 잔액 원복 필요

## 도메인 이벤트

- PaymentRecorded: 결제 기록됨
- PaymentCancelRecorded: 결제 취소 기록됨
- RefundRecorded: 환불 기록됨

## 외부 시스템 연동

### 의존성

1. Account Balance Domain

   - 잔액 업데이트

2. Party Domain
   - 거래처 정보 확인

## Audit

### 주요 감사 항목

1. 결제 관리
   - 결제 기록
   - 결제 취소
   - 환불 처리

### 감사 로그 보관

- 결제 기록: 5년
- 환불 기록: 5년

## Notification

### 알림 발생 조건

1. 고액 결제

   - 특정 금액 이상의 결제 발생 시
     - 중요도: HIGH
     - 수신자: ACCOUNT_MANAGER

2. 환불 처리
   - 환불 발생 시
     - 중요도: HIGH
     - 수신자: ACCOUNT_MANAGER

## 유스케이스

### 결제 관리

1. 결제 내역 기록

   - 결제 정보 검증
   - 결제 내역 기록
   - 거래처 잔액 업데이트
   - PaymentRecorded 이벤트 발행

2. 결제 취소 기록

   - 취소 내역 기록
   - 거래처 잔액 원복
   - PaymentCancelRecorded 이벤트 발행

3. 환불 내역 기록
   - 환불 정보 검증
   - 환불 내역 기록
   - 거래처 잔액 원복
   - RefundRecorded 이벤트 발행

### 조회

1. 결제 현황 조회

   - 거래처별 결제 현황
   - 기간별 결제 현황
   - 결제수단별 현황

2. 환불 현황 조회

   - 거래처별 환불 현황
   - 기간별 환불 현황
   - 사유별 환불 현황

3. 통계성 조회
   - 결제수단별 통계
   - 일/월별 결제 금액 추이

## 성능 요구사항

- 결제 내역 기록: 1초 이내
- 결제 조회: 0.5초 이내

## 데이터 정책

- 결제 기록: 5년 보관
- 환불 기록: 5년 보관
