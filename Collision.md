- 디스플레이 오브젝트들이 서로 충돌했는지 체크하는 메서드를 가진 클래스

1) Bullet 클래스가 벽에 충돌했는지 체크
``` .actionscript
public static function bulletToWall(bullet:Bullet):Boolean
{
	if(bullet.y < 0 || bullet.y > Framework.viewport.height || bullet.x < 0 || bullet.x > Framework.viewport.width)
	{
		return true;
	}
	return false;
}
* 충돌이면 true, 아니면 false 반환
```

2. Object간의 충돌 체크
``` .actionscript
public static function ObjectToObject(object1:DisplayObject, object2:DisplayObject):Boolean
{
	var tempwidth2 : Number  = object2.width*0.7;				//물체의 스케일을  0.7로 하여 충돌 검사 (애매한 경우를 처리하기 위해서)
	var tempHeiht2 : Number  = object2.height*0.7;
	var tempx2 : Number = object2.x + (object2.width*0.3)/2;
	var tempy2 : Number = object2.y + (object2.height*0.3)/2;
	
	var tempwidth1 : Number  = object1.width*0.7;				//물체의 스케일을  0.7로 하여 충돌 검사 (애매한 경우를 처리하기 위해서)
	var tempHeiht1 : Number  = object1.height*0.7;
	var tempx1 : Number = object1.x + (object1.width*0.3)/2;
	var tempy1 : Number = object1.y + (object1.height*0.3)/2;
	
	var object1Rectangle : CollisionRectangle = new CollisionRectangle(tempx1, tempx1+tempwidth1, tempy1, tempy1+tempHeiht1);
	var object2Rectangle : CollisionRectangle = new CollisionRectangle(tempx2, tempx2+tempwidth2, tempy2, tempy2+tempHeiht2); 
			
	if(object1Rectangle.left < object2Rectangle.right && object1Rectangle.top < object2Rectangle.bottom && 
		object1Rectangle.right > object2Rectangle.left && object1Rectangle.bottom > object2Rectangle.top)
		return true;
			
	return false;
}
```

2) CollisionRectangle 클래스 - 오브젝트의 크기 정보를 가진 클래스
``` .actionscript
public function CollisionRectangle(left:Number, right:Number, top:Number, bottom:Number)
{
	_left = left;
	_right = right;
	_top = top;
	_bottom = bottom;
}
```
