# Audit Policy

## 개요

시스템의 모든 중요 데이터 변경에 대한 이력을 추적하고 관리하기 위한 정책입니다. 공통된 감사 정책을 기반으로 하되, 도메인별 특화된 요구사항을 수용할 수 있는 유연한 구조를 제공합니다.

## 공통 감사 정책

### 필수 기록 항목

- 작업자 정보

  - staffId: 작업자 ID
  - staffName: 작업자 이름
  - role: 작업 시점의 권한

- 작업 정보

  - occurredAt: 작업 발생 시간
  - type: 작업 유형 (CREATE/UPDATE/DELETE)
  - domain: 작업이 발생한 도메인
  - entityType: 대상 엔티티 유형
  - entityId: 대상 엔티티 ID
  - actionType: 도메인별 상세 작업 유형

- 변경 내용
  - beforeValue: 변경 전 데이터
  - afterValue: 변경 후 데이터
  - description: 변경 사유 또는 설명

### 보관 정책

- 기본 보관 기간: 3년
- 중요 데이터 변경 이력: 5년
  - 가격 정보
  - 결제 정보
  - 거래처 정보
- 법적 필수 보관 데이터: 관련 법령에 따름

### 접근 권한

- 조회 권한: ADMIN, AUDIT_VIEWER
- 설명 수정 권한: ADMIN
- 데이터 수정 불가 (append-only)

## 도메인별 감사 정책

### Product Catalog Domain

- 중점 감시 항목
  - 제품 가격 변경
  - 제품 상태 변경
- 추가 기록 항목
  - 가격 변경 시 변경 사유 필수

### Sales Domain

- 중점 감시 항목
  - 주문 상태 변경
  - 견적/판매 금액 변경
  - 반품 처리
- 추가 기록 항목
  - 상태 변경 시 처리 사유
  - 금액 변경 시 승인자 정보

### Inventory Domain

- 중점 감시 항목
  - 재고 수량 변경
  - 재고 이동
  - 재고 실사
- 추가 기록 항목
  - 수량 변경 사유
  - 실사 결과

### Party Domain

- 중점 감시 항목
  - 거래처 기본 정보 변경
  - 가격 정책 변경
  - 거래처 상태 변경
- 추가 기록 항목
  - 정보 변경 시 승인자
  - 가격 정책 변경 사유

### Payment Domain

- 중점 감시 항목
  - 결제 상태 변경
  - 환불 처리
- 추가 기록 항목
  - 환불 사유
  - 처리자 메모

### Purchase Domain

- 중점 감시 항목
  - 발주 상태 변경
  - 입고 처리
- 추가 기록 항목
  - 상태 변경 사유
  - 입고 검수 정보

## 구현 가이드

### 기본 구조

```typescript
interface AuditLog {
  id: string;
  staffId: string;
  staffName: string;
  role: string;
  occurredAt: Date;
  type: AuditType;
  domain: DomainType;
  entityType: string;
  entityId: string;
  actionType: string;
  beforeValue: string;
  afterValue: string;
  description: string;
  createdAt: Date;
}

interface DomainAuditLog extends AuditLog {
  additionalFields: Record<string, any>;
}
```

### 이벤트 기반 기록

1. 도메인 이벤트 발생
2. Audit 이벤트 변환
3. 비동기 처리로 이력 기록

### 조회 인터페이스

1. 기본 조회 조건

   - 기간별 조회
   - 도메인별 조회
   - 작업자별 조회
   - 엔티티별 조회

2. 도메인별 특화 조회
   - 각 도메인의 요구사항에 맞는 조회 조건 제공

## 모니터링

1. 감사 이력 생성 현황
2. 도메인별 변경 빈도
3. 특이 패턴 감지
4. 보관 기간 임박 데이터 관리
