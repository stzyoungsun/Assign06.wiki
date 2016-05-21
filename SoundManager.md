- 프레임워크에서 재생할 사운드 리소스를 관리하는 클래스
- 재생 및 멈춤이 가능하며, 특정 사운드를 반복해서 재생시킬 수 있다.
- 싱글턴 패턴이 적용됨

1) 사운드 추가
``` .actionscript
/**
 * 사운드 매니저에 사운드 리소스를 등록하는 메서드. 이미 등록된 이름으로 다시 추가할 수 없다.
 * @param resourceName - 추가하려는 리소스의 이름
 * @param sound - 추가하려는 Sound 객체
 */
public function addSound(resourceName:String, sound:Sound):void
{
	if(_soundResource[resourceName])
	{
		throw new Error(resourceName + " already added to Sound manager.");
	}
	_soundResource[resourceName] = sound;
}
```

2) 사운드 제거
``` .actionscript
/**
 * 사운드 매니저에 등록된 리소스를 제거하는 메서드 
 * @param resourceName - 제거하려는 리소스의 이름
 */
public function removeSound(resourceName:String):void
{
	if(_soundResource[resourceName])
	{
		delete _soundResource[resourceName];
	}
	else
	{
		throw new Error("Invalid sound resource name. Check your sound resource name");
	}
}
```
3) 재생
``` .actionscript
/**
 * resourceName에 해당하는 사운드 리소스를 재생시키는 메서드 . loop가 true이면 반복 재생한다.
 * @param resourceName - 재생시키려는 리소스의 이름
 */
public function play(resourceName:String, loop:Boolean = false):void
{
	var sound:Sound = _soundResource[resourceName];
	
	// 등록되지 않은 리소스의 경우 Error throw
	if(sound == null)
	{
		throw new Error("Invalid sound resource name. Check your sound resource name");
	}
	
	// loop가 false이면 단순 재생
	if(!loop)
	{
		sound.play();
	}
	// loop가 true이고, _loopedPlayingState가 STOP이면 반복 재생 설정
	else if(loop && _loopedPlayingState == STOP)
	{
		_currentChannel = sound.play();
		_currentChannel.addEventListener(Event.SOUND_COMPLETE, onComplete);
		_currentResourceName = resourceName;
		_loopedPlayingState = PLAY;
	}
}

/**
 * 사운드 재생이 완료되면 호출되는 메서드. play를 호출해서 다시 사운드를 재생하도록 한다.
 * @param event - 발생한 이벤트 정보를 갖고있는 Event 객체
 */
private function onComplete(event:Event):void
{
	_currentChannel.removeEventListener(event.type, onComplete);
	_loopedPlayingState = STOP;
	// play 호출
	play(_currentResourceName, true);
}
```

4) 멈춤
``` .actionscript
/**
 * 현재 반복 재생되고 있는 사운드를 멈추는 메서드 
 */
public function stopLoopedPlaying():void
{
	// _loopedPlayingState가 PLAY 상태일때만 구문 실행
	if(_loopedPlayingState == PLAY)
	{
		_currentChannel.stop();
		_loopedPlayingState = STOP;
	}
}
```