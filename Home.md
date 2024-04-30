# API 문서
# API 리스트업
|API종류|API명|설명|완료여부|
|:---|:---|:---|:-:|
|계정 관리|[로그인](https://github.com/Ward-Group/Ward_Server/wiki/%EB%A1%9C%EA%B7%B8%EC%9D%B8)|소셜 로그인|완료||
||[회원가입](https://github.com/Ward-Group/Ward_Server/wiki/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85)|회원 가입|완료|
||[유저 정보 삭제](https://github.com/Ward-Group/Ward_Server/wiki/%EC%9C%A0%EC%A0%80-%EC%A0%95%EB%B3%B4-%EC%82%AD%EC%A0%9C)|회원 탈퇴|링크만 연결 내용 수정 필요|
|상품 정보|[전체 상품 목록](https://github.com/Ward-Group/Ward_Server/wiki/%EC%A0%84%EC%B2%B4-%EC%83%81%ED%92%88-%EB%AA%A9%EB%A1%9D)|전체 목록을 조회|완료|
||[오늘 마감 목록 ](https://github.com/Ward-Group/Ward_Server/wiki/%EC%98%A4%EB%8A%98-%EB%A7%88%EA%B0%90-%EB%AA%A9%EB%A1%9D)|오늘 마감되는 목록을 조회|링크만 연결 내용 수정 필요|
||[상품 상세](https://github.com/Ward-Group/Ward_Server/wiki/%EC%83%81%ED%92%88-%EC%A1%B0%ED%9A%8C)|개별 상품 상세 내용을 조회|완료|
||[상품 등록](https://github.com/Ward-Group/Ward_Server/wiki/%EC%83%81%ED%92%88-%EB%93%B1%EB%A1%9D)|상품 생성|완료|
||[상품 수정](https://github.com/Ward-Group/Ward_Server/wiki/%EC%83%81%ED%92%88-%EC%88%98%EC%A0%95)|상품 업데이트|완료|
||[상품 삭제](https://github.com/Ward-Group/Ward_Server/wiki/%EC%83%81%ED%92%88-%EC%82%AD%EC%A0%9C)|상품 삭제|완료|
||[추천 브랜드](https://github.com/Ward-Group/Ward_Server/wiki/%EC%B6%94%EC%B2%9C-%EB%B8%8C%EB%9E%9C%EB%93%9C-%EB%AA%A9%EB%A1%9D)|추천 브랜드 목록|링크만 연결 내용 수정 필요|
|발매정보|[발매정보 목록](https://github.com/Ward-Group/Ward_Server/wiki/%EB%B0%9C%EB%A7%A4%EC%A0%95%EB%B3%B4-%EB%AA%A9%EB%A1%9D)|발매 목록 조회|완료|
||[발매목록(랭킹) 조회]()|발매 목록 랭킹순 조회|링크만 연결 내용 수정 필요|
||[발매목록(오늘 마감) 조회]()|오늘 마감 발매 목록 조회|링크만 연결 내용 수정 필요|
||[발매목록(오늘 등록) 조회]()|오늘 등록 발매 정보 조회|링크만 연결 내용 수정 필요|
||[발매목록(공개 예정) 조회]()|공개 예정 발매 정보 조회|링크만 연결 내용 수정 필요|
||[발매목록(발매 확정) 조회]()|발매 확정 발매 정보 조회|링크만 연결 내용 수정 필요|
||[발매정보 수정](https://github.com/Ward-Group/Ward_Server/wiki/%EB%B0%9C%EB%A7%A4%EC%A0%95%EB%B3%B4-%EC%88%98%EC%A0%95)|발매정보 수정|완료|
||[발매정보 등록](https://github.com/Ward-Group/Ward_Server/wiki/%EB%B0%9C%EB%A7%A4%EC%A0%95%EB%B3%B4-%EB%93%B1%EB%A1%9D)|발매 정보 등록|완료|
||[발매정보 삭제](https://github.com/Ward-Group/Ward_Server/wiki/%EB%B0%9C%EB%A7%A4%EC%A0%95%EB%B3%B4-%EC%82%AD%EC%A0%9C)|발매 정보 삭제|완료|
|응모|[관심 목록 ](https://github.com/Ward-Group/Ward_Server/wiki/%EA%B4%80%EC%8B%AC-%EB%AA%A9%EB%A1%9D)|관심 목록 조회|링크만 연결 내용 수정 필요|
||[응모 내역](https://github.com/Ward-Group/Ward_Server/wiki/%EC%9D%91%EB%AA%A8-%EB%82%B4%EC%97%AD-%EB%AA%A9%EB%A1%9D)|응모 체크 했고 진행 중인 목록 조회|링크만 연결 내용 수정 필요|
||[당첨자 발표 내역](https://github.com/Ward-Group/Ward_Server/wiki/%EB%8B%B9%EC%B2%A8-%EB%B0%9C%ED%91%9C-%EC%83%81%ED%92%88-%EB%AA%A9%EB%A1%9D)|응모 체크 했고 발표 시간 지난 상품 조회|링크만 연결 내용 수정 필요|
||[마감 내역](https://github.com/Ward-Group/Ward_Server/wiki/%EB%A7%88%EA%B0%90-%EB%82%B4%EC%97%AD)|응모 체크 했고 구매 가능 기간도 지난 상품 조회?|링크만 연결 내용 수정 필요||
||[응모 자동 완성](https://github.com/Ward-Group/Ward_Server/wiki/%EC%9D%91%EB%AA%A8-%EC%9E%90%EB%8F%99-%EC%99%84%EC%84%B1)|구글폼 등 자동 완성 기능 |링크만 연결 내용 수정 필요||

---
# 개요
## API 소개
* **신발 응모 정보를 시작으로 하여 의류, 잡화 등으로 확장을 염두에 두고 있는 발매 정보 제공 서비스 개발을 위한 API 문서입니다.** 현재 신발, 의류 등의 발매 정보를 얻기 위해서 인스타그램이나 브랜드 공식 홈페이지, 커뮤니티 등에서 소모되는 시간이 많습니다. 이를 줄여주기 위한 서비스를 만들고자 합니다. 프로젝트는 직무 역량 강화를 위해 모여 시작하였으며 최종적으로는 출시와 운영까지 목표로 하고 있습니다.

## 공통 요청/응답 형식
1. 요청 데이터 형식: JSON 형식(application/json) or 폼데이터(application/x-www-form-urlencoded) 등
2. 응답 성공, 실패 여부: success 필드에서 성공 실패 설명 or 상태 코드를 통해 제공

## 공통 에러
만약 API 간 공통되는 에러 코드가 존재한다면, 문서의 한 섹션에 에러 코드를 모아두고 관리를 하는 것이 효율적입니다. 혹시 이런 에러 코드를 모아둘 섹션이 마땅치 않다면, 이를 개요 문서에 정리하고 각 API에 공통 에러 테이블을 링크로 연결하는 것은 어떨까요? 문서의 한 섹션에 공통 에러를 제공하면 각 API에 에러 코드를 각각 추가하지 않아도 되고, 변경도 한 곳에만 하면 되니 테크니컬라이터 입장에서는 문서 정합성 유지에도 큰 도움이 됩니다.

---
# 시작하기
아무리 API 레퍼런스가 잘 작성되었다 할지라도, 해당 API를 어떤 순서로 어떻게 사용하는지를 설명하는 개발 가이드가 없다면 어떨까요? 일회성으로 API를 한번 호출하고 끝나면 편하겠지만, 많은 경우에 특정 API를 호출하기 전에 인증 API 등의 선제적 API를 호출해야 한다거나, 관리자 사이트 등에서 인증키 정보 등을 획득해야 할 경우, 이런 일련의 시작하기(Getting Started) 과정이 필요합니다. 하지만, API 문서에서 시작하기 내용이 누락된 경우가 실제로 많이 존재하는데요. 고객사에서 API 문서를 요청했을 때 Swagger 등의 링크나 API 명세서만 제시하는 경우가 대표적입니다. Swagger는 훌륭한 API 도구이지만, 사용 순서를 문서화 할 수 있는 공간에 제약이 있기 때문에 Swagger 링크와는 별개로 별도의 문서에 API의 사용 순서를 설명하는 시작 가이드를 제작하는 것이 바람직합니다.
* 사전 작업
  * 시작 가이드에는 사전에 인증키(App key)를 어떻게 발급할 수 있고 어떤 용도로 사용되는지 상세히 설명되어야 합니다.
* API 사용 시퀀스
  *  API 사용 시퀀스가 존재한다면 넘버링 형식으로 시퀀스를 정리하는 것이 좋습니다.

---
# API 레퍼런스
앞서 'API는 특정 기술을 사용하기 위한 약속이다' 라고 했는데요. 이 약속들은 보통 요청 방식, 요청 파라미터 유형, 파라미터의 필수 여부 등을 의미합니다. 개발자는 이 약속들을 확인하고 용도에 맞게 코드를 작성해야 합니다. 앞서 이야기한 카카오워크 Bot에서는 멤버 조회, 채팅방 생성, 메시지 전송 등의 API를 사용해야 하는데요. 이런 API 별 요청과 응답을 정리해 놓은 문서가 바로 API 레퍼런스인데요. API 레퍼런스는 대게 요청(Request)와 응답(Response)로 구성됩니다.

### 요청 (Request)
먼저 API 요청을 제대로 하기 위해서는 특정 항목들을 일정 포맷에 따라 호출해야 하는데요. API 요청을 문서로 정리할 때 저희는 Request Syntax, Request Header, Request Element로 구분하고, 모든 서비스에 이 구성을 적용하고 있습니다.

![image](https://github.com/Ward-Group/Ward_Server/assets/135934401/a9f17bda-3c31-4748-868d-506a6aa65aaa)

1. Request Syntax
   * Request Syntax는 API의 형태, 구조에 대한 정의를 나타냅니다. API가 어떤 메서드를 사용하고, 요청 URL의 형태는 무엇인지, 그리고 코드 예제가 함께 제공되어야 합니다.
![image](https://github.com/Ward-Group/Ward_Server/assets/135934401/7717e4d2-f30b-49cc-a69f-280590029ff2)

2. Request Element
Request Element는 해당 요청의 실제 메시지/내용이 해당됩니다. Request Element에는 API를 요청하기 위한 파라미터와 파라미터의 유형, 필수 여부와 설명, 제약 사항 등이 제공되어야 합니다. 간혹 Element가 없는 요청도 있는데요. 대표적으로 정보를 불러올 때 사용하는 GET 메서드에서 Element가 없는 요청이 나타나기도 합니다.

### 응답(Response)
응답은 API 요청에 대한 결과값을 의미합니다. 예를 들어 특정 채팅방에 메시지를 전송했을 때 메시지가 정상적으로 전송되었는지 전송 결과를 확인할 수 있습니다.
1. Response Element
Response Element에서는 API 요청에 대한 결과값을 확인할 수 있습니다. 요청한 API의 메서드에 따라 응답 형태는 달라질 수 있는데요. POST와 같이 값을 Body에 실어보낼 때는 해당 값이 잘 저장되었는지, 전달되었는지를 나타내는 성공여부를 나타내기도 하고, GET과 같이 특정 정보를 조회하거나 받아올 때는 값들을 코드로 확인할 수 있거나 자동적으로 다운로드 되기도 합니다.
Response Element에는 필드, 필드 유형, 필수 여부와 설명이 제공되어야 합니다. 만약 개발자가 특정 고객 정보에서 이름과 고객의 메일 주소를 가져오고 싶은 경우라면, 이름과 메일 주소의 필드 이름이 각각 무엇인지 알아야겠죠?

---
# 참고
* [카카오엔터프라이즈 기술블로그 Tech&(테크앤):티스토리](https://tech.kakaoenterprise.com/127)
* [kakao i 기술문서](https://docs.kakaoi.ai/)