# FFmpeg 구문
## 기본적인 구성
FFmpeg 구문은 다음과 같이 구성됩니다.
```
ffmpeg.exe (전역 옵션) (입력1 옵션) -i (입력1) ... (입력n 옵션) -i (입력n) (출력1 옵션) (출력1) ... (출력m 옵션) (출력m)
```
가령, input.mpg 파일의 비디오 코덱을 h264, 오디오 코덱을 pcm_s16le로 하여 mp4 컨테이너에 output.mp4로 저장하고 싶다면 다음과 같이 입력합니다.
```
ffmpeg.exe -i input.mpg -c:v h264 -c:a pcm_s16le output.mp4
```
위에서 `-i input.mpg`는 `input.mpg` 파일을 입력받으라는 뜻입니다.  
`-c:v h264`는 codec:video라는 뜻이며, 비디오 코덱으로 h264 코덱을 사용하겠다는 뜻입니다.  
`-c:a pcm_s16le`는 codec:audio라는 뜻이며, 오디오 코덱으로 pcm_16le를 사용하겠다는 뜻입니다.  
마지막 `output.mp4`는 출력 대상이 `output.mp4`라는 뜻입니다.