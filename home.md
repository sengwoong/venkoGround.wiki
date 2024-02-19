# Next.js 기반의 원격 라이브 강의 및 화면 공유 플랫폼

이 플랫폼은 Next.js를 기반으로 구축되어 원격으로 원할한 커뮤니케이션을 제공합니다. 강사는 강의를 진행하고 학생들은 화면을 공유하여 설명을 받을 수 있습니다.

## 주요 기능
- **라이브 강의:** 강사가 실시간으로 강의를 진행하고, 학생들은 실시간으로 수업을 듣습니다.
- **화면 공유:** 강사와 학생들은 자신의 화면을 공유하여 다른 참여자들과 내용을 공유할 수 있습니다.
- **드로우 설명:** 화면을 공유하면서 강사는 화면에 그림을 그려 설명을 보다 명확히 할 수 있습니다.

## 기술 스택
- **Frontend:** Next.js, React tailwind Tanstack radix-ui
- **Backend:** Node.js, Express.js typeScript prisma uploadthing Clerk
- **상태 관리:** zustand
- **데이터베이스:** Mysql 
- **실시간 통신:** Livekit Liveblocks

## 구현 계획

1. Clerk 을 이용한 이메일로 가입
2. uploadthing 으로 사진업로드
3. 드로우 설명을 공유할 그룹 생성 및 드로우 테이블로 설명듣기
4. Livekit 으로 화면 공유 및 Liveblocks 으로 드로우 설명 기능 구현
5. 배포 및 유지보수

이 플랫폼을 통해 학생들은 언제 어디서나 강의를 듣고 강사와 소통할 수 있으며, 강사는 보다 효율적으로 강의를 진행할 수 있습니다.

# 화면

## 로그인 서비스

![스크린샷 2024-02-19 오전 10 09 22](https://github.com/sengwoong/venkoGround/assets/92924243/3a811bac-38ae-4c9a-bbb7-2c7a85846e24)

로그인 입니다. 이메일로그인이있고 이메일을 넣으면 이메일 인증을 받아야합니다.

![스크린샷 2024-02-19 오전 10 09 41](https://github.com/sengwoong/venkoGround/assets/92924243/27401695-0ab8-4b23-8063-f0cecdfde93c)

로그인 관리자 페이지입니다.

---

## 스트리밍 페이지
![스크린샷 2024-02-19 오전 10 03 53](https://github.com/sengwoong/venkoGround/assets/92924243/28ca3d17-1e71-4be3-8d8b-e41eb4029979)

스티리밍 키값을 받아서 서버에 배포합니다.
obs 에 연결하여 사용합니다.

![스크린샷 2024-02-19 오전 10 04 14](https://github.com/sengwoong/venkoGround/assets/92924243/92040007-3d0d-4c1b-9e14-db76947a6d94)

obs 키값을 세팅합니다.

![스크린샷 2024-02-19 오전 10 04 31](https://github.com/sengwoong/venkoGround/assets/92924243/78df45f3-88bc-4cbb-bc7f-2fa270729f16)

채팅모드를 설정 합니다.

![스크린샷 2024-02-19 오전 10 04 56](https://github.com/sengwoong/venkoGround/assets/92924243/f72af584-1a91-43e2-be74-6d405c1199c6)

방송 과 라이브 채팅은 livekit에서 가져옵니다.

![스크린샷 2024-02-19 오전 10 05 59](https://github.com/sengwoong/venkoGround/assets/92924243/ccf8037c-902c-490c-8def-beb3916364f7)

관리자 페이지 입니다.


![스크린샷 2024-02-19 오전 10 06 17](https://github.com/sengwoong/venkoGround/assets/92924243/33c3f11e-4fde-49d4-8da8-27d8d660e297)

검색 페이지 입니다.


---
## 그룹페이지
![스크린샷 2024-02-19 오전 10 08 06](https://github.com/sengwoong/venkoGround/assets/92924243/b322455a-384f-4565-a4f0-04297608b329)

그룹 검색및 관리등이 가능합니다.


![스크린샷 2024-02-19 오전 10 08 22](https://github.com/sengwoong/venkoGround/assets/92924243/39503bae-f846-4747-9621-8d48099b6913)

사이드 드래그 가능한 그룹 메뉴바 입니다.
보드를 생성합니다.
생성한 보드는 함꼐그리기와 연동됩니다.

![스크린샷 2024-02-19 오전 10 08 37](https://github.com/sengwoong/venkoGround/assets/92924243/8832fb03-23c2-4a9b-8140-2903c20a1784)

보드 링크를 복사하거나
이름및 이미지를 바꾸거나
보드를 지울수 있습니다.
클릭시 같이그리기로 이동합니다.

---

## 드로우 페이지

![스크린샷 2024-02-19 오전 10 10 33](https://github.com/sengwoong/venkoGround/assets/92924243/7b6ec7c7-a335-45ec-a1f6-efb0db637fd6)

![스크린샷 2024-02-19 오전 10 10 41](https://github.com/sengwoong/venkoGround/assets/92924243/d8cf337a-aa80-4032-95be-d028f8166b35)

![스크린샷 2024-02-19 오전 10 10 50](https://github.com/sengwoong/venkoGround/assets/92924243/2cf06314-5120-478b-854f-0b71d1f78ffc)


![스크린샷 2024-02-19 오전 10 11 05](https://github.com/sengwoong/venkoGround/assets/92924243/dbe1629d-9f60-41cb-8a47-78be404c4547)


함께 그리고 협업이 가능합니다!
랜덤으로 색깔이 골리지고 유저정보가 뜨면서 협업하는 sass 폴렛폼을 만들었습니다

색깔변경과 앞으로뒤로 상자를 옮기고 필기를 할수도있습니다.
만든것을 마음에 안들면 뒤로가기 앞으로가기등을 활용 할 수 있습니다..
