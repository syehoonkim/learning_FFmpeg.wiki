# FFmpeg 예시 구문 분석
이제 앞에서 예로 들었던 ffmpeg 구문을 분석해 봅시다.
```
ffmpeg -hwaccel cuda -i input.mxf -filter_complex "[0:1][0:2]amerge=inputs=2[a],[a]asplit=2[a1][a2],[0:0]format=yuv420p,fps=30000/1001,hwupload_cuda,yadif_cuda=0,split=3[t][w][c],[t]scale_cuda=1280:720[v1],[w]scale_cuda=640:360,hwdownload,format=yuv420p[v2],[c]scale_cuda=224:126,hwdownload,format=yuv420p[c1],[c1]select='isnan(prev_selected_t)+gte(t-prev_selected_t,10)+gt(scene,0.65)'[cr]" -map [v1] -c:v h264_nvenc -profile:v main -level:v 4 -b:v 2.5M -g 15 -bf:v 2 -b_ref_mode 1  -map [a1] -c:a aac -b:a 128k -y "D:\test\out.mp4"  -map [v2] -c:v wmv2 -b:v 1m -map [a2] -c:a wmav2 -b:a 128k -ac 2 -y "D:\test\out.wmv" -map [cr] -vsync 0 -f image2 -frame_pts 1 "D:\TEST\jpg%d.jpg"
```
어려워 보이지만 천천히 따라가면 됩니다.
1. ```-hwaccel cuda```는 nVIDIA의 CUDA 하드웨어 가속을 사용하겠다는 전역 옵션입니다.