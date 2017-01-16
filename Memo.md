# 個人的なメモ

## imcSound
* `imcSound.GetPlayingMusicInst()` で取得できるobjectの型は `imcSound::ISoundObject`
* `imcSound::ISoundObject` の関数などは `imcSound.ISoundObject` を参照すれば見れる
    * `imcSound::ISoundObject` はC++の型なので `userData`型
    * `imcSound.ISoundObject` はluaの型なので `table`型
* `imcSound.PlayMusic(playlistname, trackno)`
    * plaulistnameは`string`型
    * tracknoは`number`型

### ISoundObject
* Play()
* Pause()
* Stop()
* IsPlaying()
    * 1 or 0を返す

