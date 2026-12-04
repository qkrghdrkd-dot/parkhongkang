
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>카메라 테스트</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    padding: 30px 15px;
    background: #101827;
    color: white;
    font-family: Arial, sans-serif;
    text-align: center;
}

.container {
    max-width: 750px;
    margin: auto;
}

h1 {
    font-size: 30px;
    margin-bottom: 10px;
}

.description {
    color: #bdc7d8;
    margin-bottom: 25px;
}

.video-box {
    background: #000;
    border: 2px solid #34445e;
    border-radius: 15px;
    overflow: hidden;
    width: 100%;
    aspect-ratio: 16 / 9;
    display: flex;
    align-items: center;
    justify-content: center;
}

video {
    width: 100%;
    height: 100%;
    object-fit: contain;
}

.placeholder {
    color: #9ca3af;
    padding: 15px;
}

.buttons {
    display: flex;
    gap: 12px;
    margin-top: 20px;
}

button {
    flex: 1;
    padding: 16px;
    border: none;
    border-radius: 10px;
    font-size: 17px;
    font-weight: bold;
    cursor: pointer;
    color: white;
}

#startButton {
    background: #16a34a;
}

#stopButton {
    background: #dc2626;
}

button:disabled {
    opacity: 0.45;
    cursor: not-allowed;
}

#status {
    margin-top: 20px;
    padding: 15px;
    border-radius: 10px;
    background: #263449;
    color: #dbeafe;
    line-height: 1.6;
    white-space: pre-line;
    word-break: keep-all;
}

.notice {
    margin-top: 20px;
    color: #9ca3af;
    font-size: 13px;
    line-height: 1.8;
}

@media(max-width: 450px) {
    h1 {
        font-size: 24px;
    }

    button {
        font-size: 14px;
        padding: 14px 5px;
    }
}
</style>
</head>

<body>

<div class="container">

    <h1>📷 카메라 테스트</h1>

    <p class="description">
        카메라를 켜고 실시간 영상을 확인하세요.
    </p>

    <div class="video-box">

        <video id="camera" autoplay playsinline muted
        style="display:none;"></video>

        <div id="placeholder" class="placeholder">
            카메라가 꺼져 있습니다.
        </div>

    </div>

    <div class="buttons">

        <button id="startButton" onclick="startCamera()">
            카메라 켜기
        </button>

        <button id="stopButton" onclick="stopCamera()" disabled>
            카메라 끄기
        </button>

    </div>

    <div id="status" role="status" aria-live="polite">
        카메라를 켜려면 버튼을 눌러주세요.
    </div>

    <div class="notice">
        🔒 개인정보 보호 안내<br>
        영상과 음성을 저장하지 않습니다.<br>
        외부 서버로 전송하지 않습니다.<br>
        카메라 영상은 현재 브라우저에서만 표시됩니다.
    </div>

</div>

<script>

let cameraStream = null;

const video = document.getElementById("camera");
const placeholder = document.getElementById("placeholder");
const statusBox = document.getElementById("status");

const startButton = document.getElementById("startButton");
const stopButton = document.getElementById("stopButton");

// 카메라 켜기
async function startCamera() {

    if (cameraStream) {
        return;
    }

    if (!navigator.mediaDevices ||
        !navigator.mediaDevices.getUserMedia) {

        statusBox.textContent =
        "오류: 이 브라우저에서는 카메라 기능을 사용할 수 없습니다.\n" +
        "HTTPS 주소에서 접속했는지 확인해주세요.";

        return;
    }

    startButton.disabled = true;

    statusBox.textContent =
    "카메라 연결을 요청하고 있습니다.\n브라우저의 권한 요청을 허용해주세요.";

    try {

        const stream =
        await navigator.mediaDevices.getUserMedia({
            video: true,
            audio: false
        });

        cameraStream = stream;

        video.srcObject = cameraStream;
        video.style.display = "block";
        placeholder.style.display = "none";

        await video.play();

        startButton.disabled = true;
        stopButton.disabled = false;

        statusBox.textContent =
        "카메라가 정상적으로 켜졌습니다!";

    } catch (error) {

        startButton.disabled = false;

        let message = "카메라를 실행할 수 없습니다.";

        if (error.name === "NotAllowedError") {
            message =
            "카메라 권한이 거부되었습니다.\n" +
            "브라우저 주소창의 사이트 설정에서 카메라 권한을 허용해주세요.";

        } else if (error.name === "NotFoundError") {
            message =
            "카메라를 찾을 수 없습니다.\n" +
            "카메라가 컴퓨터에 연결되어 있는지 확인해주세요.";

        } else if (error.name === "NotReadableError") {
            message =
            "카메라를 사용할 수 없습니다.\n" +
            "다른 프로그램이 카메라를 사용 중인지 확인해주세요.";

        } else if (error.name === "SecurityError") {
            message =
            "보안 문제로 카메라를 실행할 수 없습니다.\n" +
            "HTTPS 환경에서 다시 접속해주세요.";

        } else if (error.name === "AbortError") {
            message =
            "카메라 실행이 중단되었습니다.\n" +
            "다시 시도해주세요.";

        } else if (error.name === "TypeError") {
            message =
            "카메라 요청을 처리할 수 없습니다.\n" +
            "브라우저와 접속 주소를 확인해주세요.";
        }

        statusBox.textContent = "❌ " + message;

        if (cameraStream) {
            cameraStream.getTracks().forEach(track => track.stop());
            cameraStream = null;
        }

        video.srcObject = null;
        video.style.display = "none";
        placeholder.style.display = "block";
    }
}

// 카메라 끄기
function stopCamera() {

    if (cameraStream) {

        cameraStream.getTracks().forEach(track => {
            track.stop();
        });

        cameraStream = null;
    }

    video.srcObject = null;
    video.style.display = "none";
    placeholder.style.display = "block";

    startButton.disabled = false;
    stopButton.disabled = true;

    statusBox.textContent =
    "카메라가 꺼졌습니다.";

}

// 페이지를 떠날 때 카메라 종료
window.addEventListener("pagehide", stopCamera);

</script>

</body>
</html>
