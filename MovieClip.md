- 특정 텍스쳐들을 반복해서 화면에 출력함으로써 애니메이션을 재생시키는 것과 같은 효과를 주는 클래스
- 재생할 텍스쳐를 벡터인자로 넘겨줄 수 있으며, 해당 벡터에 존재하는 텍스쳐만 재생된다.
- flag에 따라 한번만 재생이 가능하다.

1) 렌더링
``` .actionscript
/**
 * 애니매이션 시작하는 함수
 */
public function start() : void 
{
	_play = true;
}
		
/**
 * 애니매이션 정지
 */		
public function stop() : void 
{
	_play = false;
	_prevTime = 0;
	dispatchEvent(new Event("stop"));
}
		
/**
 * 렌더링 버퍼에 데이터를 입력하는 메서드 <br/>
 * _play가 true일 때, 특정 주기마다 nextFrame 메서드를 호출해서 버퍼에 입력되는 텍스쳐를 바꿔준다
 */
public override function render():void
{
	super.render();
			
	if(_play)
	{
		if(getTimer() - _prevTime > 1000 / _curFrame)
		{
			nextFrame();
			_prevTime = getTimer();
		}
	}
}
		
/**
 * 화면에 출력할 텍스쳐를 변경하는 메서드
 */
public function nextFrame() : void
{
	texture = _textureVector[_imageCount++];
			
	if(_imageCount == _textureVector.length)
	{
		_imageCount = 0;
		// 한번만 재생시킴
		if(_playOnce)	stop();
	}
}
		
/**
 * 애니메이션 재생을 멈추고 특정 인덱스의 이미지를 고정으로 출력시키는 메서드 
 * @param index - 보여주려는 이미지의 인덱스 (스프라이트 시트 상의 인덱스)
 */
public function showImageAt(index:int):void
{
	stop();
			
	// 인덱스가 시트의 범위를 벗어나면 Error throw
	if(index < 0 && index >= _textureVector.length)
	{
		throw new Error("Invalid index value");
	}
			
	_imageCount = index;
	texture = _textureVector[_imageCount];
}
```