- 프레임워크에서 발사체로 사용할 Bullet 객체들을 생성하고 관리하는 클래스

1) Bullet 생성
``` .actionscript
public  function createBullet(x:Number, y:Number):void
{
	for(var i:int =0; i < _totalBullet; i++)
	{
		_bulletVector.push(new Bullet(_objectType, x, y, _texture));
		_bulletNumVector.push(i);
	}
}
```

2) Bullet 클래스 - 프레임워크에서 발사체로 사용될 객체. 발사체의 이동방식을 결정할 수 있다.
``` .actionscript
public function initBullet(x:Number, y:Number, width:Number, height:Number, angle:Number = 0, speed:Number = 1) : void
{
	this.x = x;
	this.y = y;
	this.width = width;
	this.height = height;
	this.angle = angle;
	this.speed = speed;
}
* Bullet의 위치, 크기, 각, 속도 등을 설정한다.

public function shootingState(state : Function = null, bulletNum : Number =0) : void 
{
	_shootingState = state;
	if(state == null)
		this.y -= 5;
	else
		_shootingState(bulletNum);
}
* 발사체를 이동시키는 메서드. state 함수에 따라서 발사체가 이동된다. state가 null이면 기본적으로 y값이 감소되는 방식으로 이동한다.
```