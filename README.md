# termux-srt-extract

Video ke andar wale subtitle ko SRT file banayein.

## Setup (pehli baar)
Termux F-Droid ya official GitHub se install karein.
```
pkg update && pkg upgrade -y
pkg install -y ffmpeg
termux-setup-storage
```

## Videos wale folder mein jayein
```
cd /sdcard/Download/Series
```

## Subtitle check karein
```
ffmpeg -i 1.mkv
```

## Ek episode
```
ffmpeg -i 1.mkv -map 0:s:0 1.srt
```

## Saare episode ek saath
```
for f in *.mkv; do
  ffmpeg -nostdin -n -v error -i "$f" -map 0:s:0 "${f%.mkv}.srt"
done
```

## Dhyan dein
- Sirf text subtitle (subrip, ass, mov_text) niklega.
- `0:s:0` pehla subtitle track hai.
- Sirf wahi video use karein jiska aapko haq hai.
