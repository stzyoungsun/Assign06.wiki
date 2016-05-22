- 프레임워크에서 구동되기 위한 기본적인 설정들을 하는 클래스
- 디바이스에 입력되는 외부 이벤트(터치, 키 입력)를 관리하기 위해 네이티브 스테이지에 이벤트를 등록
- Stage3D 렌더링을 위한 Context3D 생성 요청
- 매 프레임마다 render 메서드 호출 -> 해당 메서드는 Painter의 render 메서드를 호출한다. Painter의 render 메서드는 버텍스 데이터와 인덱스 데이터를 이용해 drawTriangle을 실행하여 화면에 객체를 그려준다.

1) 네이티브 스테이지에 이벤트 등록
``` .actionscript
	// 이벤트 리스너 등록 
	_nativeStage.addEventListener(Event.ENTER_FRAME, onEnterFrame); 
	_nativeStage.addEventListener(TouchEvent.TOUCH_BEGIN, onTouch); 
	_nativeStage.addEventListener(TouchEvent.TOUCH_MOVE, onTouch); 
	_nativeStage.addEventListener(TouchEvent.TOUCH_END, onTouch); 
	_nativeStage.addEventListener(MouseEvent.MOUSE_DOWN, onTouch); 
	_nativeStage.addEventListener(MouseEvent.MOUSE_MOVE, onTouch); 
	_nativeStage.addEventListener(MouseEvent.MOUSE_UP, onTouch); 
	_nativeStage.addEventListener(KeyboardEvent.KEY_DOWN, onKey); 
	_nativeStage.addEventListener(KeyboardEvent.KEY_UP, onKey); 

	// Stage3D context 생성 요청 
	_stage3D = _nativeStage.stage3Ds[0]; 
	_stage3D.addEventListener(Event.CONTEXT3D_CREATE, onContextCreated); 
	_stage3D.requestContext3D(); 

* 마우스, 터치, 키보드와 같이 외부 입력 이벤트를 등록하고 Context3D 생성에 대한 이벤트와 엔터 프레임 이벤트를 등록한다.
```

2) 마우스, 터치 이벤트 처리
* 모바일 플랫폼에서 실행될 것이기 때문에 터치이벤트만 처리하면 되지만, PC환경에서 개발하고 디버깅도 해줘야하기 때문에 마우스 이벤트도 함께 처리하였다.
``` .actionscript  
private function onTouch(event:Event):void
{
	if(!_started) return;
			
	var globalX:Number;
	var globalY:Number;
			
	if(event is MouseEvent)
	{
		globalX = (event as MouseEvent).stageX;
		globalY = (event as MouseEvent).stageY;
				
		// 마우스 클릭 상태인지 체크
		if (event.type == MouseEvent.MOUSE_DOWN)    _leftMouseDown = true;
		else if (event.type == MouseEvent.MOUSE_UP) _leftMouseDown = false;
	}
	else
	{
		globalX = (event as TouchEvent).stageX;
		globalY = (event as TouchEvent).stageY;
	}

* 마우스이벤트인지 터치이벤트인지 구분 후에 현재 화면에 클릭 혹은 터치된 위치를 얻어온다.

	// event.type에 따라서 터치 상태를 정의
	switch (event.type)
	{
		case TouchEvent.TOUCH_BEGIN:	_touch.phase = TouchPhase.BEGAN; break;
		case TouchEvent.TOUCH_MOVE:		_touch.phase = TouchPhase.MOVED; break;
		case TouchEvent.TOUCH_END:		_touch.phase = TouchPhase.ENDED; break;
		case MouseEvent.MOUSE_DOWN:		_touch.phase = TouchPhase.BEGAN; break;
		case MouseEvent.MOUSE_UP:		_touch.phase = TouchPhase.ENDED; break;
		case MouseEvent.MOUSE_MOVE:		_touch.phase = (_leftMouseDown ? TouchPhase.MOVED : TouchPhase.HOVER); break;
	}

* 마우스 혹은 터치의 상태에 따라서 터치 상태를 정의한다.

	// 터치 위치를 _sPoint, _touch에 입력
	_sPoint.x = _touch.globalX = _stage.stageWidth  * (globalX - _viewPort.x) / _viewPort.width;
	_sPoint.y = _touch.globalY = _stage.stageHeight * (globalY - _viewPort.y) / _viewPort.height;

* Touch 객체에 위치 정보를 입력한다.

	// 터치이벤트 생성
	var touchEvent:framework.event.TouchEvent = new framework.event.TouchEvent(_touch, framework.event.TouchEvent.TOUCH, true)
			
	// 터치의 상태가 HOVER이면 터치된 위치에 존재하는 오브젝트를 _touchedObject에 저장 후 dispatchEvent 호출
	if(_touch.phase == TouchPhase.HOVER)
	{
		_touchedObject = _stage.hitTest(_sPoint);
		_touchedObject.dispatchEvent(touchEvent);
	}
	// 그 외의 상태라면, _touchedObject에 저장된 객체의 dispatchEvent를 호출
	else
	{
		// _touchedObject에 저장된 오브젝트의 dispatchEvent 호출
		_touchedObject.dispatchEvent(touchEvent);
	}
}

* 터치상태가 HOVER면 현재 터치 혹은 클릭된 위치에 존재하는 객체를 반환 후 이벤트를 디스패치시킨다.
* BEGAN, MOVED, ENDED와 같은 상태라면 이벤트 디스패치한다. (해당 상태가 되기 위해선 무조건 HOVER를 거치기 때문에 터치된 위치의 객체를 찾는 구문은 넣지 않는다)

```

3) 키보드 이벤트 처리

``` .actionscript
private function onKey(event:KeyboardEvent):void
{
	event.preventDefault();
	stage.dispatchEvent(event);
}

* 기본적으로 AIR에서 처리하는 이벤트를 동작하지 않게하기 위해 event.preventDefault를 호출한다.
```

4) render 메서드
``` .actionscript
/**
 * Stage3D에 객체를 출력시키는 메서드. 매 프레임마다 호출된다
 */
public function render():void
{
	_painter.nextFrame();
	// 스테이지의 크기에 맞춰 직교투영 행렬을 설정
	_painter.setOrthographicProjection(_stage.stageWidth, _stage.stageHeight);
	// blendFactor 설정
	_painter.setDefaultBlendFactors(true);
	// 렌더링 버퍼 클리어
	_context3D.clear(1.0, 1.0, 1.0, 1.0);
	// 스테이지에 등록된 모든 객체의 render 메서드 호출
	
	_stage.render();
	// @FIXME jihwan.ryu 드로우콜 횟수 출력 - 화면 출력으로 변경
	_statsDisplay.text = String(_painter.drawCount);
	
	_painter.finishQuadBatch();
	
	// 버퍼에 그려진 데이터를 화면에 출력
	_context3D.present();
	// 행렬 초기화
	_painter.resetMatrix();
	// 드로우콜 초기화
	_painter.drawCount = 0;
}

* 매 프레임마다 render 메서드가 호출된다. Painter 객체에 대해서는 Painter 부분에서 설명할 예정
* 중간에 _stage.render 메서드가 호출되는데, 이는 프레임워크 스테이지에 등록된 모든 자식들을 순회하며 render를 실행한다.
그로인해 스테이지에 등록된 모든 객체들이 화면에 렌더링된다.
```
