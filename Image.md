- 텍스쳐가 적용되어 화면에 출력되는 디스플레이 객체
- Quad를 상속받고 있지만 구조상 Quad는 거의 사용되지 않고 있다. (Quad를 없애고 바로 DisplayObject를 상속받는 구조를 사용해야 했는데, 다른 작업이 바빠 그러지 못했습니다)

(1) 렌더링
``` .actionscript
public override function render():void
{
	var painter:Painter = Framework.painter;
	painter.batch(this, _texture);
}
* Painter 객체의 batch를 호출해서 배칭하도록 한다.
```

(2) 버퍼 데이터 생성
``` .actionscript
	_vertexData = new <Number>
	[
	//	X,	Y,	Z,	U,	V
		0,	0,	0,	0,	0,
		width,	0,	0,	1,	0,
		0,	height,	0,	0,	1,
		width,	height,	0,	1,	1,
	]
* 데이터 포맷은 X, Y, Z, U, V
* U, V 값은 배칭될 때 새로 적용된다.
```