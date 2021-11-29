## Users

#### 로그인
<code>POST /login</code> : 로그인 후 사용자/관리자 정보 전달

#### 회원가입
<code>POST /getCustomerIDs</code> : 회원가입 시, 새로운 사용자 아이디 중복 체크를 위함   
<code>POST /signup</code> : 회원가입 작성 내역 전달

## Customer
#### 주차 예약
<code>POST /customer/getAlreadyReserved</code> : 사용자가 선택한 시간대에 이미 예약된 목록  
<code>POST /customer/createResv</code> : 예약 등록

#### 예약 내역
<code>POST /customer/getPersonalResv</code> : 개인 예약 내역   
<code>POST /customer/cancelResv</code> : 고객의 예약 취소 시

#### 마이페이지 - 개인정보
<code>POST /customer/getPersonalInfo</code> : 개인 정보(*)

#### 마이페이지 - 개인정보 수정
<code>POST /customer/getPersonalInfo</code> : 개인 정보(*)  
<code>POST /customer/editPersonalInfo</code> : 개인 정보 변경

#### 마이페이지 - 포인트 충전
<code>POST /customer/getPersonalPoint</code> : 개인 보유 포인트       
<code>POST /customer/chargePoint</code> : 충전 후 포인트

## Admin
#### 고객 정보 조회
<code>GET /master/getCustomerInfos</code> : 전체 고객 정보

#### 고객 예약 조회
<code>GET /master/getCustomerResv</code> : 전체 고객 예약내역   
<code>POST /master/cancelResv</code> : 관리자가 고객의 예약 취소 시(**)

#### 모니터링 페이지
<code>GET /master/getMonitoring</code> : 모든 주차 자리 상태 및 정보   
<code>POST /master/cancelResv</code> : 관리자가 고객의 예약 취소 시(**)   
<code>POST /master/addSlot</code> : 주차 자리 추가 시 변경된 slot 정보 전달

#### 주차장 접근 제어
<code>POST /master/checkCar</code> : 예약된 차량인지 확인

#### 주차장 사용 통계
<code>GET /master/statistics</code> : 사용자 통계 