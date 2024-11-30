# Inventory Domain

## 개요

Inventory는 제품의 재고를 관리하는 도메인입니다. 제품의 수량, 위치, 입/출고 기록을 관리하며, 공급자별 재고 관리를 지원하여 효율적인 재고 운영이 가능하도록 합니다.

## 핵심 개념

### ProductItem (재고 품목)

실제 보관/관리되는 제품의 재고 단위입니다.

#### 속성

- 필수 속성

  - productId: 제품 ID
  - supplierId: 공급자 ID (TradingParty)
  - location: 보관 위치 (string)
  - quantity: 수량
  - createdAt: 생성일시
  - updatedAt: 수정일시

- 선택 속성
  - lastReceivedAt: 마지막 입고일시
  - safetyStock: 안전 재고
  - optimalStock: 적정 재고
  - note: 비고

### InventoryHistory (재고 이력)

재고 변동 내역을 기록합니다.

#### 속성

- 필수 속성
  - productItemId: 재고 품목 ID
  - quantity: 변동 수량
  - type: 변동 유형
  - reason: 변동 사유
  - occurredAt: 발생일시
  - createdBy: 처리자

#### 변동 유형

- RECEIVE: 입고
- SHIP: 출고
- ADJUST: 조정
- COUNT: 실사
- MOVE: 이동

## 비즈니스 규칙

1. 수량 관리

   - 재고 수량은 0 이상이어야 함
   - 모든 재고 변동은 이력이 기록되어야 함
   - 재고 변동 시 변동 사유 필수 입력

2. 위치/공급자 관리

   - 동일 제품/공급자의 재고는 한 위치에 중복해서 등록 불가

3. 안전재고 관리

   - 재고가 안전재고 미만이 되면 알림 발생

4. 실사 관리
   - 실사 결과와 실제 수량이 다를 경우 조정 이력 생성
   - 실사 시 메모 입력 가능

## 도메인 이벤트

- ProductItemCreated: 신규 재고 품목 등록
- ProductItemUpdated: 재고 품목 정보 수정
- StockChanged: 재고 수량 변경
- StockMoved: 재고 이동
- StockBelowSafety: 안전재고 미만 발생
- InventoryAdjusted: 재고 실사 후 조정

## 외부 시스템 연동

### 의존성

1. Product Catalog Domain

   - 제품 정보 확인
   - 제품 상태 확인

2. Party Domain

   - 공급자 정보 확인

3. Purchase Domain
   - 입고 정보 수신
   - 재고 증가 처리

## Audit

### 주요 감사 항목

1. 재고 관리
   - 수량 변경
   - 위치 변경
   - 실사 조정

### 감사 로그 보관

- 재고 변동 이력: 5년
- 실사 이력: 5년

## Notification

### 알림 발생 조건

1. 안전재고 관련

   - 재고가 안전재고 미만일 때
     - 중요도: HIGH
     - 수신자: INVENTORY_MANAGER

2. 재고 실사 관련
   - 실사 결과 차이 발생 시
     - 중요도: MEDIUM
     - 수신자: INVENTORY_MANAGER

## 유스케이스

### 재고 관리

1. 신규 재고 품목 등록

   - 제품/공급자 유효성 검증
   - 중복 등록 검사
   - 재고 품목 등록
   - ProductItemCreated 이벤트 발행

2. 입고 처리

   - 재고 품목 확인
   - 수량 증가
   - 이력 기록
   - StockChanged 이벤트 발행

3. 출고 처리

   - 재고 품목 확인
   - 출고 가능 수량 검증
   - 수량 감소
   - 이력 기록
   - StockChanged 이벤트 발행
   - 안전재고 체크 및 알림 발행

4. 재고 이동

   - 출발/도착 위치 검증
   - 이동 수량 확인
   - 재고 이동 처리
   - 이력 기록
   - StockMoved 이벤트 발행

5. 재고 실사
   - 현재 재고 수량 확인
   - 실사 수량 입력
   - 차이 발생 시 조정 이력 생성
   - 알림 발행
   - InventoryAdjusted 이벤트 발행

### 조회

1. 재고 현황 조회

   - 제품별 재고 현황
   - 위치별 재고 현황
   - 공급자별 재고 현황
   - 재고 부족 현황

2. 재고 이력 조회
   - 제품별 이력
   - 위치별 이력
   - 기간별 이력
   - 유형별 이력

## 성능 요구사항

- 재고 현황 조회: 1초 이내
- 재고 변동 처리: 0.5초 이내
- 대량 입/출고 처리: 100건/초 이상

## 데이터 정책

- 재고 변동 이력: 3년 보관
- 실사 이력: 5년 보관 실사 이력: 5년간 보관
