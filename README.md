<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>구글 시트 연결 시험</title>
  <style>
    body { font-family: sans-serif; max-width: 420px; margin: 40px auto; padding: 0 16px; }
    label { display: block; margin-top: 12px; }
    input { width: 100%; box-sizing: border-box; padding: 8px; font-size: 16px; }
    button { margin-top: 16px; margin-right: 8px; padding: 8px 16px; font-size: 16px; }
    pre { background: #f2f2f2; padding: 12px; min-height: 24px; white-space: pre-wrap; word-break: break-all; }
    #error { color: red; }
  </style>
</head>
<body>
  <h1>구글 시트 연결 시험</h1>

  <label for="date">날짜</label>
  <input type="date" id="date">

  <label for="menu">메뉴</label>
  <input type="text" id="menu" placeholder="예: 비빔밥">

  <button type="button" id="saveBtn">저장하기</button>
  <button type="button" id="loadBtn">읽어 오기</button>

  <p id="status"></p>
  <p id="error"></p>

  <h2>시트의 답</h2>
  <pre id="result"></pre>

  <script>
    const SHEET_URL = "https://script.google.com/macros/s/AKfycby2beWTUhAWJQOAwb2pg1DAJGCD3Ef1pKeUYPQJq9v0xMdo7Wqlw3UBAJO-drC28BL6/exec";

    // 값들을 주소 뒤에 붙여 GET으로 부르고, 시트의 답(객체)을 돌려줍니다.
    async function callSheet(params) {
      const url = SHEET_URL + "?" + new URLSearchParams(params).toString();

      let response;
      try {
        response = await fetch(url);
      } catch (e) {
        throw new Error("연결하지 못했어요. 인터넷 연결이나 시트의 배포 설정을 확인하세요. (" + e.message + ")");
      }

      if (!response.ok) {
        throw new Error("연결하지 못했어요. (HTTP " + response.status + ")");
      }

      try {
        return await response.json();
      } catch (e) {
        throw new Error("시트의 답이 JSON 형식이 아니에요. 배포 주소와 권한을 확인하세요.");
      }
    }

    const dateInput = document.getElementById("date");
    const menuInput = document.getElementById("menu");
    const saveBtn = document.getElementById("saveBtn");
    const loadBtn = document.getElementById("loadBtn");
    const statusText = document.getElementById("status");
    const errorText = document.getElementById("error");
    const resultBox = document.getElementById("result");

    async function send(params) {
      errorText.textContent = "";
      resultBox.textContent = "";
      statusText.textContent = "시트에 요청하는 중...";
      saveBtn.disabled = true;
      loadBtn.disabled = true;

      try {
        const data = await callSheet(params);
        resultBox.textContent = JSON.stringify(data);
        if (!data.ok) {
          errorText.textContent = data.error || "알 수 없는 오류가 생겼어요.";
        }
      } catch (e) {
        errorText.textContent = e.message;
      } finally {
        statusText.textContent = "";
        saveBtn.disabled = false;
        loadBtn.disabled = false;
      }
    }

    // 달력의 "2026-12-24"를 "20261224"로 바꿉니다.
    function getDate() {
      return dateInput.value.replaceAll("-", "");
    }

    saveBtn.addEventListener("click", () => {
      const date = getDate();
      const menu = menuInput.value.trim();
      if (!date || !menu) {
        errorText.textContent = "날짜와 메뉴를 모두 입력하세요.";
        return;
      }
      send({ date: date, menu: menu });
    });

    loadBtn.addEventListener("click", () => {
      const date = getDate();
      if (!date) {
        errorText.textContent = "날짜를 입력하세요.";
        return;
      }
      send({ date: date });
    });
  </script>
</body>
</html>
