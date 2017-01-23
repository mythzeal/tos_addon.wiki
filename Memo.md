# Sound
## imcSound
* `imcSound.GetPlayingMusicInst()` で取得できるobjectの型は `imcSound::ISoundObject`
* `imcSound::ISoundObject` の関数などは `imcSound.ISoundObject` を参照すれば見れる
    * `imcSound::ISoundObject` はC++の型なので `userData`型
    * `imcSound.ISoundObject` はluaの型なので `table`型
* `imcSound.PlayMusic(playlistname, playtype)`
    * plaulistnameは`string`型
    * playtypeは`number`型 ※この引数変えても特に変化が無い気がする

### ISoundObject
* Play()
* Pause()
* Stop()
* IsPlaying()
    * 1 or 0を返す

----

## List
* List:Element(idx)
* List:KeyPtr(idx)
* List:Head()
* List:InvalidIndex()
* List:Next(idx)
* List:FirstInorder()
* List:Key(idx)
* List:NextInorder(idx)

----

# Skin

## frame
* wiki_add

## gauge
* gauge_old
