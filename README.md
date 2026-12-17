# 시창청음 레슨 예약 (lesson-booking)

안지영 선생님 시창청음 레슨 예약 캘린더의 웹 페이지입니다.

- 학생용 주소: https://ahnji-0.github.io/Lesson-booking/
- 선생님 관리 모드: https://ahnji-0.github.io/Lesson-booking/?admin=1
- 구성: `index.html` 단일 파일 (외부 라이브러리·서버 없음)
- 운영 시간: 2026년 12월 28일(월)부터 월–금 11:00–17:00(7타임), 그 전은 월–금 14:00–20:00(7타임), 50분 1:1 레슨 (토·일 휴무)
  - 12/28은 병원 일정으로 11:00·12:00·13:00 시간을 닫아 14:00부터 운영합니다.
- 레슨실: 서울 강남구 개포로 22길 9

## 동작 방식

- 기본(연동 전): 학생이 신청한 예약은 그 학생의 브라우저(localStorage)에만 저장됩니다.
  예약 완료 화면의 **"예약 내용 복사해서 선생님께 카톡 보내기"** 버튼으로 받은 내용을
  카카오톡에 붙여넣어 선생님께 알립니다.
- 예약은 여러 날짜·시간을 한꺼번에 골라 이름 한 번으로 신청할 수 있습니다.
  이미 예약된 시간을 고르면 **대기 신청**(`action: "waitlist"`)으로 접수되고, 예약이 취소되면 선생님이 대기 순서대로 안내합니다.
- 구글 시트 연동 완료(2026-12-05): `index.html` 의 `var GAS_WEBAPP_URL` 에 Apps Script 웹 앱
  주소(`.../exec`)가 연결되어 있습니다. 예약은 구글 시트에 저장되고 다른 학생 화면에도
  마감이 실시간(45초 주기·화면 복귀 시)으로 반영됩니다.
- 예약 장부(구글 시트): https://docs.google.com/spreadsheets/d/1qnQ92dUqj_vN4jnvWRt8mb506l7O1cHklWV2oQ0eob0/edit
- 관리 모드(`?admin=1`)에서 날짜 휴무·시간 열기/닫기·주말 특별 운영·예약 취소를 할 수 있습니다.
  연동 후에는 관리 비밀번호(Apps Script의 `ADMIN_KEY`)를 한 번 입력합니다.

## 수정 방법

```bash
git clone https://github.com/ahnji-0/Lesson-booking.git
# index.html 수정 후
git commit -am "..." && git push
```

푸시하면 GitHub Pages가 1분 안에 자동으로 다시 배포합니다.
