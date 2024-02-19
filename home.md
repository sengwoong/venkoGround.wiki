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

## 화면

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