# 🎵 AudioService

`AudioService`는 오디오 파일을 백그라운드에서 재생하기 위한 **Foreground Service**로, 홈/상세화면 양쪽에서 공통적으로 사용되는 TTS 오디오 플레이어입니다. `MediaPlayer`를 기반으로 하며, 서비스 바인딩을 통해 다른 액티비티나 프래그먼트와 연동됩니다.

---

## ✅ 주요 기능 요약

| 기능                         | 설명 |
|------------------------------|------|
| 오디오 재생 및 일시정지      | TTS로 변환된 오디오 파일을 재생하고 일시정지 |
| Foreground Service 유지       | 앱 종료 시에도 백그라운드에서 재생 유지 |
| 재생 상태 콜백 전달          | SeekBar 업데이트 등 UI 동기화를 위한 Listener 제공 |
| 트랙 완료 시 다음 트랙 전환  | `onCompletionListener` 활용 |
| 트랙 위치 지정 재생/이동     | 재생 위치 지정 및 `seekTo()` 지원 |
| 상태 유지 및 재생 동기화     | Home ↔ Original 간 재생 상태 유지 지원 |

![오디오 재생](https://github.com/user-attachments/assets/1e46fe4b-2b07-4a78-8591-755993181da9)

---

## 🔧 주요 로직 설명

### 오디오 준비 및 재생 - `prepareAudio()`

```java
public void prepareAudio(String audioFilePath, int position, boolean play) {
    mediaPlayer = new MediaPlayer();
    mediaPlayer.setDataSource(audioFilePath);
    mediaPlayer.prepareAsync();
    mediaPlayer.setOnPreparedListener(mp -> {
        if (position > 0) mp.seekTo(position);
        if (play) mp.start();
    });
}
```

- 지정된 오디오 경로를 기반으로 `MediaPlayer`를 준비하고, 필요 시 바로 재생합니다.

---

### 일시정지 및 재시작

```java
public void pauseAudio() {
    if (mediaPlayer != null && mediaPlayer.isPlaying()) {
        mediaPlayer.pause();
    }
}

public void resumeAudio() {
    if (mediaPlayer != null && isPrepared) {
        mediaPlayer.start();
    }
}
```

- `pauseAudio()`는 일시정지, `resumeAudio()`는 다시 재생을 담당합니다.

---

### 재생 위치 변경 및 진행률 전달

```java
public void seekTo(int position) {
    if (mediaPlayer != null && isPrepared) {
        mediaPlayer.seekTo(position);
    }
}

progressHandler.postDelayed(() -> {
    if (mediaPlayer.isPlaying()) {
        progressUpdateListener.onProgressUpdate(getCurrentPosition(), getDuration());
    }
}, 1000);
```

- 사용자가 SeekBar를 움직이면 `seekTo()`로 이동하고, 주기적으로 현재 진행 상태를 콜백으로 전달합니다.

---

### 다음 트랙 콜백 설정

```java
mediaPlayer.setOnCompletionListener(mp -> {
    if (nextTrackListener != null) {
        nextTrackListener.onTrackCompleted();
    }
});
```

- 트랙 재생이 완료되면 `onTrackCompleted()`를 호출하여 다음 트랙으로 넘어갈 수 있도록 합니다.

---

## 🔗 관련 클래스

- [`HomeFragment`](./HomeFragment.md): 재생 요청을 보내는 주요 UI
- [`OriginalActivity`](./PlayerActivity.md): 전체화면 플레이어 인터페이스
- [`TTSHelper`](./TTSHelper.md): 텍스트 → 오디오 파일 생성
