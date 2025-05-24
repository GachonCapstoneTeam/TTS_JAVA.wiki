# 🎧 PlayerActivity (OriginalActivity & SimplePlayerActivity)

`PlayerActivity`는 리포트를 TTS 변환한 MP3 파일을 기반으로 **오디오 플레이어** 기능을 제공합니다.  
`OriginalActivity`는 재생목록 기반의 플레이어이며, `SimplePlayerActivity`는 단일 리포트용 경량 플레이어입니다.

---

## ✅ 주요 기능 요약

| 기능                  | 설명 |
|-----------------------|------|
| 오디오 재생            | MP3 파일 기반 MediaPlayer 또는 AudioService 사용 |
| 전체 화면 UI           | 리포트 제목/내용/카테고리/날짜 표시 |
| 재생/일시정지 제어     | 버튼 클릭으로 오디오 제어 |
| SeekBar 연동          | 재생 시간 진행률 표시 및 이동 |
| PDF 연결              | 리포트 원문 PDF 링크 열기 |
| 다음/이전 트랙 제어   | OriginalActivity에서 재생목록 순환 가능 |
| 종료 시 상태 저장     | 재생 위치 및 재생 여부를 HomeFragment에 전달 |

---

## 🔧 주요 로직 설명

### ▶️ 오디오 재생 (공통)

```java
if (mediaPlayer.isPlaying()) {
    mediaPlayer.pause();
} else {
    mediaPlayer.start();
}
```

또는

```java
audioService.prepareAudio(audioFilePath, 0, true);
```

- `SimplePlayerActivity`는 `MediaPlayer`를 직접 사용하고,
- `OriginalActivity`는 `AudioService`에 바인딩하여 재생합니다.

---

### 🎚 SeekBar UI 업데이트

```java
handler.postDelayed(new Runnable() {
    @Override
    public void run() {
        int current = mediaPlayer.getCurrentPosition();
        int total = mediaPlayer.getDuration();
        seekBar.setProgress((int)((current / (float) total) * 100));
        handler.postDelayed(this, 1000);
    }
}, 1000);
```

- `OriginalActivity`는 서비스에서 `ProgressUpdateListener`로,  
- `SimplePlayerActivity`는 `Handler`로 직접 시간 진행 UI를 업데이트합니다.

---

### 📎 PDF 연결 기능

```java
Intent intent = new Intent(Intent.ACTION_VIEW);
intent.setDataAndType(Uri.parse(pdfUrl), "application/pdf");
startActivity(intent);
```

- PDF URL을 외부 앱으로 열 수 있으며, 앱이 없을 경우 안내 Toast 표시.

---

### 🔁 트랙 넘김 (OriginalActivity 전용)

```java
if (trackIndex < itemList.size() - 1) {
    trackIndex++;
    playTrack(itemList.get(trackIndex));
}
```

- 다음/이전 트랙으로 리스트 이동 및 해당 오디오 재생.

---

## 🔗 관련 클래스

- [`AudioService`](./AudioService.md): 오디오 상태를 공유하는 Foreground Service
- [`TTSHelper`](./TTSHelper.md): TTS 변환 도우미
- [`Item`](./Item.md): 리포트 데이터 모델

---
