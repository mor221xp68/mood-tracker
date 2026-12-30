# mood-tracker
<!DOCTYPE html>
<html lang="he" dir="rtl">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>MOOD TRACKER</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Pacifico&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-pastel: #f7f1ff;
      --card-bg: #ffffff;
      --text-main: #3b3355;
      --border-soft: #eadcf9;
      --handwriting: 'Pacifico', cursive;
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      padding: 20px 12px;
      background: linear-gradient(160deg, #f8efff 0%, #eef7ff 55%, #fff3f8 100%);
      color: var(--text-main);
      font-family: var(--handwriting);
      display: flex;
      justify-content: center;
      min-height: 100vh;
    }

    .notebook-card {
      width: 100%;
      max-width: 760px;
      background: var(--card-bg);
      border-radius: 28px;
      padding: 18px 20px 22px;
      box-shadow: 0 12px 30px rgba(112, 86, 168, 0.12);
      border: 2px solid var(--border-soft);
    }

    .header {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-bottom: 12px;
    }

    h1 {
      margin: 0;
      font-size: 30px;
      font-weight: 400;
      letter-spacing: 0.5px;
      color: #7b4fd6;
      line-height: 1.15;
    }

    .controls {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      align-items: center;
    }

    .entry-date {
      font-family: var(--handwriting);
      font-size: 13px;
      color: #6b5d8c;
      background: #f6f0ff;
      border: 1.5px solid #dfd0f7;
      border-radius: 999px;
      padding: 4px 10px;
    }

    button {
      font-family: var(--handwriting);
      font-size: 13px;
      border: none;
      border-radius: 999px;
      padding: 6px 13px;
      cursor: pointer;
      transition: transform 0.12s ease, opacity 0.15s ease;
    }

    button:hover {
      transform: translateY(-1px);
      opacity: 0.95;
    }

    .btn-save {
      background: #8e6cef;
      color: #ffffff;
    }

    .btn-reset {
      background: #ffe8f0;
      color: #8f3b5b;
      border: 1px solid #f7c7d9;
    }

    .table-wrap {
      overflow-x: auto;
      border-radius: 20px;
      border: 1.5px solid var(--border-soft);
    }

    table {
      width: 100%;
      border-collapse: collapse;
      table-layout: fixed;
      min-width: 540px;
    }

    thead th {
      background: #f5ecff;
      color: #6b45b8;
      font-weight: 400;
      font-size: 17px;
      padding: 6px 4px;
      border-bottom: 1.5px solid var(--border-soft);
      border-left: 1px solid #f0e6fc;
      text-align: center;
    }

    thead th:first-child {
      width: 28%;
      text-align: right;
      padding-right: 12px;
      font-size: 14px;
    }

    thead th:last-child {
      border-left: none;
    }

    tbody tr {
      border-bottom: 1px solid #f3ebfc;
    }

    tbody tr:last-child {
      border-bottom: none;
    }

    .mood-cell {
      text-align: right;
      padding: 5px 12px;
      font-size: 15px;
      font-weight: 400;
      border-left: 1px solid #f0e6fc;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .star-cell {
      text-align: center;
      padding: 4px 2px;
      border-left: 1px solid #f5effd;
    }

    .star-cell:last-child {
      border-left: none;
    }

    .star-check {
      position: absolute;
      opacity: 0;
      pointer-events: none;
    }

    .star-label {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      width: 28px;
      height: 28px;
      border-radius: 999px;
      font-size: 19px;
      color: #d5cce6;
      cursor: pointer;
      user-select: none;
      transition: transform 0.12s ease, color 0.15s ease, background 0.15s ease;
    }

    .star-label:hover {
      transform: scale(1.12);
      background: rgba(142, 108, 239, 0.08);
    }

    .star-check:checked + .star-label {
      color: var(--mood-color, #8e6cef);
      background: var(--mood-soft, #f3ecff);
      transform: scale(1.06);
    }

    /* 10 צבעים ייחודיים לכל שורת רגש */
    tr[data-mood-index="0"] { --mood-color: #d96b9a; --mood-soft: #ffe6f0; }
    tr[data-mood-index="1"] { --mood-color: #e08a4b; --mood-soft: #fff0e2; }
    tr[data-mood-index="2"] { --mood-color: #c9a227; --mood-soft: #fff9dc; }
    tr[data-mood-index="3"] { --mood-color: #4ea87b; --mood-soft: #e4f7ee; }
    tr[data-mood-index="4"] { --mood-color: #3b9ab8; --mood-soft: #e3f5fb; }
    tr[data-mood-index="5"] { --mood-color: #5c7cfa; --mood-soft: #eaefff; }
    tr[data-mood-index="6"] { --mood-color: #845ef7; --mood-soft: #f0ebff; }
    tr[data-mood-index="7"] { --mood-color: #b84fc2; --mood-soft: #fae8fc; }
    tr[data-mood-index="8"] { --mood-color: #c95b6e; --mood-soft: #ffe8ec; }
    tr[data-mood-index="9"] { --mood-color: #6c757d; --mood-soft: #eef1f4; }

    tr[data-mood-index] .mood-cell {
      background: var(--mood-soft);
      color: var(--mood-color);
    }

    .status {
      margin-top: 10px;
      font-size: 12px;
      color: #7c7099;
      text-align: left;
      min-height: 18px;
    }
  </style>
</head>
<body>
  <main class="notebook-card">
    <div class="header">
      <h1>MOOD TRACKER</h1>
      <div class="controls">
        <input type="date" id="entryDate" class="entry-date" aria-label="Entry date">
        <button type="button" class="btn-save" id="downloadBtn">הורד כדף (מחברת)</button>
        <button type="button" class="btn-reset" id="resetBtn">איפוס</button>
      </div>
    </div>

    <div class="table-wrap">
      <table>
        <thead>
          <tr>
            <th>Mood</th>
            <th>★</th>
            <th>★</th>
            <th>★</th>
            <th>★</th>
            <th>★</th>
            <th>★</th>
          </tr>
        </thead>
        <tbody id="moodBody"></tbody>
      </table>
    </div>

    <div class="status" id="statusText">שמירה אוטומטית פעילה</div>
  </main>

  <script>
    const MOODS = [
      "Joy",
      "Calm",
      "Grateful",
      "Excited",
      "Focused",
      "Hopeful",
      "Dreamy",
      "Loved",
      "Tired",
      "Sensitive"
    ];

    const STORAGE_KEY = "mood_tracker_v1";
    const tbody = document.getElementById("moodBody");
    const dateInput = document.getElementById("entryDate");
    const statusText = document.getElementById("statusText");

    function getTodayISO() {
      const now = new Date();
      const offset = now.getTimezoneOffset();
      const local = new Date(now.getTime() - offset * 60000);
      return local.toISOString().slice(0, 10);
    }

    function buildTable() {
      tbody.innerHTML = "";
      MOODS.forEach((mood, rowIdx) => {
        const tr = document.createElement("tr");
        tr.dataset.moodIndex = String(rowIdx);

        const th = document.createElement("th");
        th.className = "mood-cell";
        th.textContent = mood;
        tr.appendChild(th);

        for (let star = 1; star <= 6; star++) {
          const td = document.createElement("td");
          td.className = "star-cell";

          const id = `m${rowIdx}_s${star}`;
          const input = document.createElement("input");
          input.type = "checkbox";
          input.className = "star-check";
          input.id = id;
          input.dataset.row = String(rowIdx);
          input.dataset.star = String(star);

          const label = document.createElement("label");
          label.className = "star-label";
          label.htmlFor = id;
          label.textContent = "★";
          label.setAttribute("aria-label", `${mood} star ${star}`);

          input.addEventListener("change", saveState);

          td.appendChild(input);
          td.appendChild(label);
          tr.appendChild(td);
        }

        tbody.appendChild(tr);
      });
    }

    function readState() {
      const checks = {};
      tbody.querySelectorAll(".star-check").forEach((el) => {
        checks[el.id] = el.checked;
      });
      return {
        date: dateInput.value || getTodayISO(),
        checks
      };
    }

    function applyState(state) {
      if (!state) return;
      if (state.date) dateInput.value = state.date;
      const checks = state.checks || {};
      tbody.querySelectorAll(".star-check").forEach((el) => {
        el.checked = Boolean(checks[el.id]);
      });
    }

    function saveState() {
      const state = readState();
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
        statusText.textContent = "נשמר אוטומטית בדפדפן";
      } catch (e) {
        statusText.textContent = "לא ניתן לשמור ב-localStorage";
      }
    }

    function loadInitialState() {
      const embedded = document.getElementById("embeddedState");
      if (embedded) {
        try {
          const parsed = JSON.parse(embedded.textContent);
          applyState(parsed);
          saveState();
          return;
        } catch (e) {}
      }

      dateInput.value = getTodayISO();
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (raw) applyState(JSON.parse(raw));
      } catch (e) {}
    }

    function downloadNotebookPage() {
      const state = readState();
      const docClone = document.documentElement.cloneNode(true);

      // הסרת מצב ישן אם קיים והטמעת הסימונים הנוכחיים בתוך הקובץ המורד
      const oldEmbedded = docClone.querySelector("#embeddedState");
      if (oldEmbedded) oldEmbedded.remove();

      const scriptEl = document.createElement("script");
      scriptEl.type = "application/json";
      scriptEl.id = "embeddedState";
      scriptEl.textContent = JSON.stringify(state);
      docClone.querySelector("body").appendChild(scriptEl);

      // סימון attribute checked ישירות ב-HTML כדי שיישמר גם בתצוגה סטטית
      docClone.querySelectorAll(".star-check").forEach((el) => {
        if (state.checks[el.id]) {
          el.setAttribute("checked", "checked");
        } else {
          el.removeAttribute("checked");
        }
      });

      const dateVal = docClone.querySelector("#entryDate");
      if (dateVal) dateVal.setAttribute("value", state.date);

      const htmlContent = "<!DOCTYPE html>\n" + docClone.outerHTML;
      const blob = new Blob([htmlContent], { type: "text/html;charset=utf-8" });
      const url = URL.createObjectURL(blob);

      const a = document.createElement("a");
      a.href = url;
      a.download = `mood-tracker-${state.date}.html`;
      document.body.appendChild(a);
      a.click();
      a.remove();
      URL.revokeObjectURL(url);

      statusText.textContent = `הורד עמוד למחברת: mood-tracker-${state.date}.html`;
    }

    document.getElementById("downloadBtn").addEventListener("click", downloadNotebookPage);
    document.getElementById("resetBtn").addEventListener("click", () => {
      tbody.querySelectorAll(".star-check").forEach((el) => {
        el.checked = false;
      });
      saveState();
      statusText.textContent = "הסימונים אופסו";
    });
    dateInput.addEventListener("change", saveState);

    buildTable();
    loadInitialState();
  </script>
</body>
</html>
