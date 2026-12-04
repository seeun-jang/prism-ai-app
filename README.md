<p align="center">
  <a href="https://prism-ai-seeun.streamlit.app/"><img src="assets/prism_banner.png" alt="PRISM AI — 자료를 이해하고, 다음 배움을 찾다." width="100%"></a>
</p>

<p align="center">
  <a href="https://prism-ai-seeun.streamlit.app/"><img src="https://static.streamlit.io/badges/streamlit_badge_black_white.svg" alt="Open in Streamlit"></a>
  &nbsp;
  <img src="https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white" alt="Python 3.11+">
  <img src="https://img.shields.io/badge/Streamlit-1.66-FF4B4B?logo=streamlit&logoColor=white" alt="Streamlit 1.66">
  <img src="https://img.shields.io/badge/Gemini-API-7053a1?logo=googlegemini&logoColor=white" alt="Gemini API">
</p>

<p align="center">
  <a href="https://prism-ai-seeun.streamlit.app/"><b>▶ 앱 바로 실행하기</b></a>
  &nbsp;·&nbsp;
  <a href="#화면-미리보기">화면 미리보기</a>
  &nbsp;·&nbsp;
  <a href="#기능">기능</a>
  &nbsp;·&nbsp;
  <a href="#로컬-실행">로컬 실행</a>
</p>

---

# PRISM AI · 포스터에서 다음 배움까지

공모전·대외활동·학회 포스터를 읽고, 준비에 필요한 실제 도서와 논문을 찾아주는 멀티모달 앱입니다.
기존 PRISM 로고와 흰색·보라색 테마를 유지합니다.

> 무료 호스팅이라 한동안 접속이 없으면 앱이 잠들 수 있습니다. "Zzzz" 화면이 보이면 **Yes, get this app back up!** 을 누르고 30초 정도 기다려 주세요.

![PRISM AI 첫 화면](assets/screenshots/home.png)

## 화면 미리보기

| 포스터 분석 결과 | 도서·논문 연결 |
| --- | --- |
| ![사진에서 읽은 사실과 준비 조건을 반영한 설명](assets/screenshots/analysis_result.png) | ![포스터 주제와 연결된 도서·논문 카드](assets/screenshots/books_papers.png) |
| 사진에서 읽은 사실과 AI의 준비 제안을 나눠 보여 줍니다. | 확인 가능한 출처 링크와 함께 도서·논문을 추천합니다. |

<table>
  <tr>
    <td width="300"><img src="assets/screenshots/mobile.png" alt="PRISM AI 모바일 화면" width="280"></td>
    <td>
      <b>휴대폰에서도 사용할 수 있어요</b><br><br>
      아래 QR을 휴대폰 카메라로 비추면 바로 열립니다.<br><br>
      <img src="assets/prism_mobile_qr.png" alt="PRISM AI 실행 링크 QR 코드" width="160">
    </td>
  </tr>
</table>

> 위 화면은 앱의 **예시 화면 보기 · AI 요청 없음** 기능으로 만든 설명용 결과입니다.

## 기능
- 포스터 분석: 사진 업로드, 실시간 카메라 미리보기와 수동 촬영, 최대 3회 자동 분석
- 음성 조건 입력: 내 수준·관심 분야·준비 기간을 60초 이내 WAV로 말하고 텍스트로 확인·수정
- 다섯 결과 항목: 자료명·핵심 내용·필요한 지식·준비 방향·확인할 사항
- 관찰과 제안 구분: 사진에서 읽은 사실과 AI의 준비 제안을 따로 표시
- 자료 찾기: Open Library 도서와 Crossref 논문 서지 검색, 출처 링크, 교보문고·arXiv 검색 연결
- 논문 읽기: 기존 PDF 핵심·데이터셋·원문 근거 기능 유지
- JSON 리서치 노트 저장

## 배포 주소

| 구분 | 주소 |
| --- | --- |
| 화면 (Streamlit Community Cloud) | https://prism-ai-seeun.streamlit.app/ |
| 백엔드 (Vercel) | https://my-ai-api-xi.vercel.app/ |

## 로컬 실행
`pip install -r requirements.txt` 이후 `streamlit run app.py`로 실행합니다.
Streamlit Secrets에는 `API_URL`, `APP_ACCESS_CODE`를 등록합니다. 실제 값은 저장소에 넣지 않습니다.
Gemini API 키는 Vercel 백엔드에만 둡니다.

## 사용 범위
카메라는 사용자가 켤 때만 작동합니다. 영상 미리보기는 로컬이며, 분석을 선택한 프레임만 전송합니다.
자동 분석은 결과를 받은 뒤 15초 간격으로 최대 3회이고 비슷한 화면은 건너뜁니다. 영상 스트림 전체를 AI에 보내지 않습니다.
카메라·마이크 권한과 기기가 필요합니다. 지원이 어려운 환경에서는 사진 업로드·간편 촬영을 사용할 수 있습니다.
공모전 마감·자격·수치는 반드시 원본으로 확인하세요. 서지 검색 결과는 전자책 전문이나 가격·재고 정보가 아닙니다.
공개 서지 목록의 누락·갱신 지연이 있을 수 있으며, 한국어 도서는 외부 서점 검색도 확인할 수 있습니다.
이미지·음성·논문은 사용자가 분석을 선택할 때 서버와 Gemini로 전송되며, 앱 DB에 저장하지 않습니다.
`assets/example_poster.png`는 실제 모집을 하지 않는 가상 공모전 시험 자료입니다.
