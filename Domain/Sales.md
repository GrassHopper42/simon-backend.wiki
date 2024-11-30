# Sales Domain

## 개요

Sales는 제품의 판매 프로세스를 관리하는 도메인입니다. 견적 작성부터 판매 완료, 결제, 배송에 이르는 전체 판매 생명주기를 관리하며, 반품 프로세스도 포함합니다.

## 핵심 개념

### Quote (견적)

고객의 구매 의향을 확인하기 위한 문서입니다.

#### 속성

- 필수 속성

  - code: 견적번호
  - tradingPartyId: 거래처 ID (거래 계정)
  - staffId: 판매자 ID
  - status: 견적 상태
  - totalAmountWithVat: 총 금액(포함가)
  - totalAmountWithoutVat: 총 금액(별도가)
  - createdAt: 생성일시
  - updatedAt: 수정일시

- 선택 속성
  - customerNote: 고객 요청사항
  - sellerNote: 판매자 메모

#### 상태

- DRAFT: 작성중
- CONVERTED: 주문 전환됨

### QuoteItem (견적 항목)

견적에 포함된 개별 제품 항목입니다.

#### 속성

- 필수 속성
  - quoteId: 견적 ID
  - productId: 제품 ID
  - productName: 제품명
  - quantity: 수량
  - unitPriceWithVat: 단가(포함가)
  - unitPriceWithoutVat: 단가(별도가)
  - amountWithVat: 금액(포함가)
  - amountWithoutVat: 금액(별도가)

### Sale (판매)

확정된 판매 정보를 관리합니다.

#### 속성

- 필수 속성

  - code: 판매번호
  - tradingPartyId: 거래처 ID (거래 계정)
  - staffId: 판매자 ID
  - status: 판매 상태
  - totalAmountWithVat: 총 금액(포함가)
  - totalAmountWithoutVat: 총 금액(별도가)
  - createdAt: 생성일시
  - updatedAt: 수정일시

- 선택 속성
  - quoteId: 견적 ID
  - deliveryAddress: 배송지 주소
  - customerNote: 고객 요청사항
  - sellerNote: 판매자 메모

#### 상태

- PENDING: 접수됨
- CONFIRMED: 승인됨
- PREPARING: 준비중
- SHIPPING: 배송중
- COMPLETED: 완료됨
- CANCELLED: 취소됨
- RETURNED: 반품됨

### SaleItem (판매 항목)

판매에 포함된 개별 제품 항목입니다.

#### 속성

- 필수 속성
  - saleId: 판매 ID
  - productId: 제품 ID
  - productName: 제품명
  - productItemId: 재고 품목 ID
  - quantity: 수량
  - unitPriceWithVat: 단가(포함가)
  - unitPriceWithoutVat: 단가(별도가)
  - amountWithVat: 금액(포함가)
  - amountWithoutVat: 금액(별도가)

### Return (반품)

판매된 제품의 반품을 관리합니다.

#### 속성

- 필수 속성
  - code: 반품번호
  - saleId: 판매 ID
  - reason: 반품 사유
  - createdAt: 생성일시
  - updatedAt: 수정일시

## 비즈니스 규칙

1. 견적 관리

   - 최소 1개 이상의 제품 포함 필요
   - 견적금액은 0보다 커야 함
   - 포함가는 별도가에 부가세(10%)를 더한 금액과 일치해야 함

2. 판매 관리

   - 재고 가용 수량 확인 필수
   - 판매금액은 0원 이상
   - 거래처의 여신한도 확인
   - 배송 시작 전까지만 취소 가능

3. 반품 처리
   - 판매 완료 후 30일 이내만 가능
   - 반품 처리 시 재고 복구
   - 반품 금액만큼 판매금액에서 차감

## 도메인 이벤트

- QuoteCreated: 견적 생성
- QuoteConverted: 견적 전환
- SaleCreated: 판매 생성
- SaleConfirmed: 판매 승인
- SaleStatusChanged: 판매 상태 변경
- SaleCancelled: 판매 취소
- SaleCompleted: 판매 완료
- ReturnCreated: 반품 처리 완료

## 외부 시스템 연동

### 의존성

1. Product Catalog Domain

   - 제품 정보 조회
   - 제품 상태 확인

2. Party Domain

   - 거래처 정보 확인
   - 거래 계정 확인
   - 여신한도 확인

3. Inventory Domain

   - 재고 확인
   - 재고 예약
   - 출고 요청

4. Payment Domain
   - 결제 처리
   - 환불 처리

## Audit

### 주요 감사 항목

1. 견적/판매 관리

   - 견적 생성/수정/전환
   - 판매 생성/수정/취소
   - 상태 변경

2. 반품 관리
   - 반품 처리
   - 재고 복구

### 감사 로그 보관

- 견적 정보: 1년
- 판매 정보: 5년
- 반품 정보: 5년

## Notification

### 알림 발생 조건

1. 판매 상태 변경

   - 승인 필요시
     - 중요도: HIGH
     - 수신자: SALES_MANAGER
   - 배송 상태 변경시
     - 중요도: MEDIUM
     - 수신자: SALES_MANAGER

2. 반품 처리
   - 반품 접수시
     - 중요도: HIGH
     - 수신자: SALES_MANAGER

## 유스케이스

### 견적 관리

1. 견적서 작성

   - 거래 계정 선택
   - 제품 정보 및 가격 확인
   - 수량 입력
   - 금액 계산 (포함가/별도가)
   - 견적서 생성
   - QuoteCreated 이벤트 발행

2. 견적의 판매 전환
   - 재고 가용성 확인
   - 거래처 여신한도 확인
   - 판매 데이터 생성
   - QuoteConverted 이벤트 발행

### 판매 관리

1. 판매 접수

   - 거래 계정 확인
   - 재고 가용성 확인
   - 여신한도 확인
   - 판매 데이터 생성
   - 재고 예약
   - SaleCreated 이벤트 발행

2. 판매 승인

   - 결제 상태 확인
   - 재고 할당 확인
   - 판매 상태 변경
   - SaleConfirmed 이벤트 발행

3. 판매 취소

   - 취소 가능 상태 확인
   - 재고 예약 취소
   - 결제 취소 요청
   - SaleCancelled 이벤트 발행

4. 반품 처리
   - 반품 가능 여부 확인
   - 반품 정보 등록
   - 재고 복구
   - 금액 차감 처리
   - ReturnCreated 이벤트 발행

### 조회

1. 견적/판매 통합 조회

   - 견적과 판매 데이터 동시 조회
   - 기간별 필터링
   - 거래처별 필터링
   - 제품별 필터링
   - 상태별 필터링 (견적: DRAFT/CONVERTED, 판매: PENDING/COMPLETED 등)
   - 정렬 (날짜순, 금액순 등)
   - 페이징 처리

2. 거래 내역 분석

   - 제품별 견적 발행 횟수
   - 제품별 판매 전환율
   - 거래처별 거래 금액 집계
   - 기간별 판매 추이
   - 미전환 견적 현황

3. 대시보드성 조회

   - 오늘의 견적 현황
   - 오늘의 판매 현황
   - 최근 판매 완료 목록
   - 고액 견적/판매 목록

4. 제품별 판매 이력

   - 제품별 견적 이력
   - 제품별 판매 이력
   - 가격 변동 이력
   - 거래처별 구매 패턴

5. 거래처별 거래 이력
   - 거래처별 견적 목록
   - 거래처별 판매 목록
   - 거래처별 선호 제품
   - 최근 거래 내역

## 성능 요구사항

- 견적/판매 등록: 1초 이내
- 판매 상태 조회: 0.5초 이내
- 일일 판매 처리: 최대 1,000건
- 통합 조회: 2초 이내

## 데이터 정책

- 견적서: 1년 보관
- 판매 기록: 5년 보관
- 반품 기록: 5년 보관
- 취소/반품 사유: 1년 보관
