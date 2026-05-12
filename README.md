[pet_recognizer.html](https://github.com/user-attachments/files/27618718/pet_recognizer.html)
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>개와 고양이 인식 서비스</title>
    <script src="https://cdn.jsdelivr.net/npm/@tensorflow/tfjs@3.21.0/dist/tf.min.js"></script>
    <style>
        /* 반응형 디자인을 위한 기본 스타일 */
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 20px;
            background-color: #f0f0f0;
            display: flex;
            flex-direction: column;
            align-items: center;
            min-height: 100vh;
            box-sizing: border-box;
        }

        h1 {
            text-align: center;
            color: #333;
            margin-bottom: 20px;
        }

        /* 카메라 비디오 요소 */
        #video {
            width: 100%;
            max-width: 400px;
            height: auto;
            border: 2px solid #333;
            border-radius: 10px;
            margin-bottom: 20px;
        }

        /* 버튼 스타일 */
        button {
            padding: 10px 20px;
            font-size: 16px;
            margin: 10px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            background-color: #4CAF50;
            color: white;
            transition: background-color 0.3s;
        }

        button:hover {
            background-color: #45a049;
        }

        button:disabled {
            background-color: #cccccc;
            cursor: not-allowed;
        }

        /* 결과 표시 영역 */
        #result {
            font-size: 24px;
            font-weight: bold;
            text-align: center;
            margin-top: 20px;
            color: #333;
        }

        /* 카운트다운 표시 */
        #countdown {
            font-size: 48px;
            font-weight: bold;
            text-align: center;
            margin-top: 20px;
            color: #ff0000;
        }

        /* 모바일 반응형 */
        @media (max-width: 600px) {
            body {
                padding: 10px;
            }

            h1 {
                font-size: 24px;
            }

            #video {
                max-width: 100%;
            }

            button {
                width: 100%;
                margin: 10px 0;
            }

            #result {
                font-size: 20px;
            }

            #countdown {
                font-size: 36px;
            }
        }
    </style>
</head>
<body>
    <h1>개와 고양이 인식 서비스</h1>
    <!-- 카메라 비디오 요소 -->
    <video id="video" autoplay playsinline></video>
    <!-- 버튼들 -->
    <div>
        <button id="startBtn">시작</button>
        <button id="retryBtn" disabled>다시 인식</button>
    </div>
    <!-- 카운트다운 표시 -->
    <div id="countdown"></div>
    <!-- 결과 표시 -->
    <div id="result"></div>

    <script>
        // 전역 변수 선언
        let model; // TensorFlow.js 모델 객체
        let video; // 비디오 요소
        let canvas; // 캔버스 요소 (숨김)
        let stream; // 카메라 스트림
        let countdownInterval; // 카운트다운 인터벌
        let isRecognizing = false; // 인식 중인지 여부

        // 페이지 로드 시 초기화
        window.onload = async function() {
            video = document.getElementById('video');
            canvas = document.createElement('canvas'); // 캔버스 생성 (화면에 표시하지 않음)
            canvas.width = 224;
            canvas.height = 224;

            // 모델 로드
            await loadModel();

            // 카메라 시작
            await startCamera();

            // 이벤트 리스너 설정
            setupEventListeners();
        };

        // TensorFlow.js 모델 로드 함수
        async function loadModel() {
            try {
                // dog 폴더의 model.json 파일에서 모델 로드
                model = await tf.loadLayersModel('model.json');
                console.log('모델 로드 완료');
            } catch (error) {
                console.error('모델 로드 실패:', error);
                alert('모델 로드에 실패했습니다. 페이지를 새로고침 해주세요. 오류: ' + error.message);
            }
        }

        // 카메라 시작 함수
        async function startCamera() {
            try {
                // 카메라 스트림 요청
                stream = await navigator.mediaDevices.getUserMedia({
                    video: { facingMode: 'environment' }, // 후면 카메라 우선
                    audio: false
                });
                video.srcObject = stream;
                console.log('카메라 시작 완료');
            } catch (error) {
                console.error('카메라 접근 실패:', error);
                alert('카메라에 접근할 수 없습니다. 카메라 권한을 허용해주세요. 오류: ' + error.message);
            }
        }

        // 이벤트 리스너 설정 함수
        function setupEventListeners() {
            document.getElementById('startBtn').addEventListener('click', startRecognition);
            document.getElementById('retryBtn').addEventListener('click', retryRecognition);
        }

        // 인식 시작 함수
        function startRecognition() {
            if (isRecognizing) return; // 이미 인식 중이면 무시
            isRecognizing = true;

            // 버튼 상태 변경
            document.getElementById('startBtn').disabled = true;
            document.getElementById('retryBtn').disabled = true;

            // 카운트다운 시작
            startCountdown();
        }

        // 카운트다운 시작 함수
        function startCountdown() {
            let count = 3; // 3초 카운트다운
            const countdownElement = document.getElementById('countdown');
            countdownElement.textContent = count;

            countdownInterval = setInterval(() => {
                count--;
                if (count > 0) {
                    countdownElement.textContent = count;
                } else {
                    clearInterval(countdownInterval);
                    countdownElement.textContent = '';
                    // 카운트다운 종료 후 이미지 캡처 및 예측
                    captureAndPredict();
                }
            }, 1000); // 1초마다 감소
        }

        // 이미지 캡처 및 예측 함수
        async function captureAndPredict() {
            try {
                // 캔버스에 비디오 프레임 그리기
                const ctx = canvas.getContext('2d');
                ctx.drawImage(video, 0, 0, 224, 224);

                // 캔버스에서 텐서 생성
                const imageTensor = tf.browser.fromPixels(canvas);
                // 모델 입력 크기에 맞게 전처리 (정규화)
                const processedTensor = imageTensor.div(255.0).expandDims(0);

                // 모델 예측
                const predictions = await model.predict(processedTensor);
                const predictionArray = predictions.dataSync();

                console.log('예측 배열:', predictionArray); // 디버깅용 로그 추가

                // 메모리 정리
                imageTensor.dispose();
                processedTensor.dispose();
                predictions.dispose();

                // 예측 결과 처리
                const labels = ['개', '고양이']; // 모델의 클래스 레이블
                const predictedIndex = predictionArray.indexOf(Math.max(...predictionArray));
                const predictedLabel = labels[predictedIndex];
                const confidence = (predictionArray[predictedIndex] * 100).toFixed(2);

                console.log('예측 결과:', predictedLabel, '신뢰도:', confidence); // 디버깅용 로그 추가

                // 결과 표시
                displayResult(predictedLabel, confidence);

                // 음성 출력 (모바일 호환성 개선)
                speakResult(predictedLabel, confidence);

                // 버튼 상태 변경
                document.getElementById('retryBtn').disabled = false;

            } catch (error) {
                console.error('예측 실패:', error);
                alert('인식에 실패했습니다. 다시 시도해주세요. 오류: ' + error.message);
                resetButtons();
            } finally {
                isRecognizing = false;
            }
        }

        // 결과 표시 함수
        function displayResult(label, confidence) {
            const resultElement = document.getElementById('result');
            const resultText = `인식 결과: ${label} (신뢰도: ${confidence}%)`;
            resultElement.textContent = resultText;
            console.log('결과 표시:', resultText); // 디버깅용 로그 추가
            alert(resultText); // 모바일 디버깅용 alert 추가
        }

        // 음성 출력 함수
        function speakResult(label, confidence) {
            const text = `인식 결과는 ${label}입니다. 신뢰도는 ${confidence}퍼센트입니다.`;
            if ('speechSynthesis' in window) {
                try {
                    const utterance = new SpeechSynthesisUtterance(text);
                    utterance.lang = 'ko-KR'; // 한국어 설정
                    utterance.rate = 0.8; // 속도 조절
                    utterance.pitch = 1; // 음높이
                    speechSynthesis.speak(utterance);
                    console.log('음성 출력 시도:', text);
                } catch (error) {
                    console.error('음성 합성 실패:', error);
                    alert(text); // 음성 실패 시 alert로 대체
                }
            } else {
                console.warn('음성 합성이 지원되지 않습니다.');
                alert(text); // 지원되지 않으면 alert
            }
        }

        // 다시 인식 함수
        function retryRecognition() {
            // 결과 초기화
            document.getElementById('result').textContent = '';
            document.getElementById('countdown').textContent = '';

            // 버튼 상태 초기화
            resetButtons();

            // 인식 시작
            startRecognition();
        }

        // 버튼 상태 초기화 함수
        function resetButtons() {
            document.getElementById('startBtn').disabled = false;
            document.getElementById('retryBtn').disabled = true;
        }

        // 페이지 언로드 시 카메라 스트림 정지
        window.onbeforeunload = function() {
            if (stream) {
                stream.getTracks().forEach(track => track.stop());
            }
        };
    </script>
</body>
</html>
