1. 화면에 출력되는 객체의 가장 기본 단위. 해당 객체를 직접 생성할 수는 없으며, 다른 클래스에 상속시켜 사용하도록 한다.
2. AIR 기본 EventDispatcher를 상속받아 이벤트를 처리한다.

1) 객체의 범위 검사
``` .actionscript
/**
 * localPoint가 해당 객체의 범위안에 들어있는지 검사하는 메서드
 * @param localPoint - 검사하려는 위치가 담긴 Point 객체
 * @return 포함되어 있으면 객체 자신을 반환, 없으면 null 반환
 */
public function hitTest(localPoint:Point):DisplayObject
{
	if (!_visible)
	{
		return null;
	}
			
	// 포함되어있는지 검사
	if (bounds.containsPoint(localPoint))
	{
		return this;
	}
			
	return null;
}

* bounds는 객체의 범위를 구하는 get 메서드이다.
* 매개변수로 입력받은 localPoint 변수가 bounds의 범위에 위치하는지 검사한 후 this 혹은 null을 반환한다.
* 현재 터치한 위치에 존재하는 객체를 검사할 때 이용된다.
```

2) 이벤트 등록
``` .actionscript
/**
 * flash.events.Eventdispatcher 클래스의 addEventListener를 오버라이딩한 메서드
 * 이벤트를 등록 후 해당 객체에 등록되는 리스너를 Dictionary 객체에 입력한다
 */
public override function addEventListener(type:String, listener:Function, useCapture:Boolean=false, priority:int=0, useWeakReference:Boolean=false):void
{
	// super 호출해서 이벤트 등록
	super.addEventListener(type, listener, useCapture, priority, useWeakReference);
			
	// _eventDictionary에 처음 입력되는 type의 경우 listener를 바로 추가
	if(_eventDictionary[type] == null)
	{
		_eventDictionary[type] = listener;
	}
	// 이전에 추가된 type이 존재할 경우 - Vector 객체로 관리
	else
	{
		// type에 해당하는 value가 Vector인 경우
		if(_eventDictionary[type] is Vector.<Function>)
		{
			// Vector에 listener 푸시
			_eventDictionary[type].push(listener);
		}
		// 그렇지 않은 경우 Vector 객체 생성
		else
		{
			var vector:Vector.<Function> = new Vector.<Function>();
			// dictionary에 입력된 listener push
			vector.push(_eventDictionary[type]);
			// 새로 입력되는 listener push
			vector.push(listener);
			// vector를 value로 설정
			_eventDictionary[type] = vector;
		}
	}
}

* 등록된 이벤트들을 관리하기 위해 Dictionary에 이벤트를 입력한다. 이미 등록된 이벤트를 또 등록하면 벡터 객체를 생성해서 관리한다.
```
3) 이벤트 제거
```.actionscript
/**
 * flash.events.Eventdispatcher 클래스의 removeEventListener 오버라이딩한 메서드
 * 이벤트 제거 후 삭제될 리스너를 Dictionary 객체에서 제거한다
 */
public override function removeEventListener(type:String, listener:Function, useCapture:Boolean=false):void
{
	// super 호출로 이벤트 제거
	super.removeEventListener(type, listener, useCapture);
			
	// Dictionary에 입력된 value가 Vector일 경우 listener에 해당하는 값을 찾아 제거
	if(_eventDictionary[type] is Vector.<Function>)
	{
		var vector:Vector.<Function> = _eventDictionary[type];
		for(var i:int = 0; i < vector.length; i++)
		{
			if(listener == vector[i])
			{
				// 해당하는 값을 Vector에서 제거
				vector.removeAt(i);
				break;
			}
		}
				
		// Vector에 요소가 남아있지 않으면 Dictionary에서 제거
		if(vector.length == 0)
		{
			delete _eventDictionary[type];
		}
	}
	// Vector가 아닌 Function 형일 경우 바로 제거
	else
	{
		delete _eventDictionary[type];
	}
}
```

4) 이벤트 발생
``` .actionscript
/**
 * 이벤트를 발생시키는 메서드 
 * @param event - 발생시키려는 Event 객체
 * @return flash.events.Event.dispatchEvent 메서드 호출
 */
public override function dispatchEvent(event:Event):Boolean
{
	var result:Boolean = false;
	// 객체가 해당 event에 대한 리스너가 등록되어 있다면 dispatchEvent 호출
	if(hasEventListener(event.type)) result = super.dispatchEvent(event);
	// 부모가 존재하고 bubbles 속성이 true면 부모의 dispatchEvent 호출
	else if(_parent != null && event.bubbles) _parent.dispatchEvent(event);
	return result;
}
```
5) 자원해제
``` .actionscript
/**
 * 해당 객체에 생성된 자원을 제거하는 메서드
 */
public function dispose():void
{
	_prevTime = 0;
	// Dictionary에 존재하는 모든 리스너를 제거
	for(var event:String in _eventDictionary)
	{
		// Dictionary의 value가 Vector일 경우 Vector에 존재하는 모든 요소를 제거
		if(_eventDictionary[event] is Vector.<Function>)
		{
			var vector:Vector.<Function> = _eventDictionary[event];
			while(vector.length != 0)
			{
				removeEventListener(event, vector.pop());
			}
		}
		// Vector가 아닌 Function 형일 경우 바로 제거
		else
		{
			removeEventListener(event, _eventDictionary[event]);
		}
	}
	// Dictionary 객체에 null 입력
	_eventDictionary = null;
}
* 상속받은 클래스에서 오버라이딩하여 해제가 필요한 부분에 대해서 재정의해준다.
```
6) 변환행렬
``` .actionscript
public function get transformationMatrix():Matrix
{
	var transformationMatrix:Matrix = new Matrix();
	// 행렬 초기화
	transformationMatrix.identity();
	
	// 객체의 상태를 매트릭스에 입력한다.
	if (_scaleX != 1.0 || _scaleY != 1.0) transformationMatrix.scale(_scaleX, _scaleY);
	if (_rotation != 0.0)                 transformationMatrix.rotate(_rotation);
	if (_x != 0.0 || _y != 0.0)           transformationMatrix.translate(_x, _y);
	
	// 피봇 적용
	if (_pivotX != 0.0 || _pivotY != 0.0)
	{
		transformationMatrix.tx = _x - transformationMatrix.a * _pivotX - transformationMatrix.c * _pivotY;
		transformationMatrix.ty = _y - transformationMatrix.b * _pivotX - transformationMatrix.d * _pivotY;
	}
	return transformationMatrix; 
}
```