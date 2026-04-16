
<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<title>SCM PRO Tool</title>
<style>
    body {
        font-family: Arial;
        background: #1e1e1e;
        color: #fff;
        padding: 20px;
    }
    .container {
        max-width: 600px;
        margin: auto;
    }
    h2 { text-align: center; }

    input, textarea {
        width: 100%;
        padding: 10px;
        margin-top: 10px;
        font-size: 16px;
        border-radius: 5px;
        border: none;
    }

    textarea {
        height: 200px;
        background: #000;
        color: #0f0;
        font-family: monospace;
    }

    button {
        padding: 10px;
        margin-top: 10px;
        width: 100%;
        font-size: 15px;
        cursor: pointer;
        border: none;
        border-radius: 5px;
    }

    .btn-group button {
        width: 32%;
        margin-right: 2%;
    }

    .header {
        background: black;
        color: #0f0;
        padding: 10px;
        font-family: monospace;
        white-space: pre-line;
    }
</style>
</head>
<body>

<div class="container">
    <h2>SCM PRO Tool</h2>

    <div class="header" id="previewHeader"></div>

    <input type="text" id="inputBox" placeholder="Nhập số hoặc dán nhiều dòng rồi Enter">

    <div class="btn-group">
        <button onclick="clearAll()">Xóa</button>
        <button onclick="undo()">Undo</button>
        <button onclick="downloadTxt()">TXT</button>
    </div>

    <textarea id="output" readonly></textarea>

    <p><b>Tổng số:</b> <span id="total">0</span></p>
</div>

<script>
let dataList = JSON.parse(localStorage.getItem("scmData")) || [];

function formatDate() {
    const now = new Date();
    const day = String(now.getDate()).padStart(2, '0');
    const hours = String(now.getHours()).padStart(2, '0');
    const minutes = String(now.getMinutes()).padStart(2, '0');

    const months = ["JAN","FEB","MAR","APR","MAY","JUN",
                    "JUL","AUG","SEP","OCT","NOV","DEC"];

    return `${day}${months[now.getMonth()]}/${hours}${minutes}`;
}

function getHeader() {
    return `SCM/1\nSGN.${formatDate()}`;
}

function process(num) {
    if (!/^\d{5}$/.test(num)) return null;

    let suffix = "VJ";

    if (num.startsWith("000") || num.startsWith("00")) {
        suffix = "QH";
    } else if (num.startsWith("0")) {
        suffix = "JE";
    }

    return `.AKE.${num}${suffix}`;
}

function render() {
    document.getElementById("previewHeader").innerText = getHeader();

    let output = dataList.join("\n");
    document.getElementById("output").value = output;
    document.getElementById("total").innerText = dataList.length;

    localStorage.setItem("scmData", JSON.stringify(dataList));
}

function addInput(value) {
    let parts = value.split(/\s+/);

    parts.forEach(p => {
        let res = process(p);
        if (res) dataList.push(res);
    });

    render();
}

// ENTER để nhập nhanh
document.getElementById("inputBox").addEventListener("keydown", function(e) {
    if (e.key === "Enter") {
        e.preventDefault();
        addInput(this.value);
        this.value = "";
    }
});

function clearAll() {
    if (confirm("Xóa toàn bộ?")) {
        dataList = [];
        render();
    }
}

function undo() {
    dataList.pop();
    render();
}

function downloadTxt() {
    let content = getHeader() + "\n" + dataList.join("\n");

    let blob = new Blob([content], { type: "text/plain" });
    let a = document.createElement("a");
    a.href = URL.createObjectURL(blob);
    a.download = "SCM.txt";
    a.click();
}

render();
</script>

</body>
</html>
