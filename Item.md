1) Item 특정

* Coin : 게임내 재화를 살수 있는 아이템 (날개 구입가능)
* Heart : 게임내 케릭터의 체력
* 젤리 : 게임내 케릭터의 파워게이지

***

2) Item 드랍

``` .actionscript
/**
 * @param itemCount 적 폭파시 생기는 아이템 개수
 * @param startx 적 폭파시 적의 x값
 * @param starty 적 폭파시 적의 y값
 * 폭파한 적위치의 따라 랜덤으로 아이템 개수가 증가 합니다.
 */		
public function ItemGroup(itemCount : Number, startx : Number, starty : Number, stage : Sprite)
{
	_itemCount = itemCount;
	_stage = stage
				
	for(var i : Number =0; i < _itemCount; ++i)
	{
		var randomNumber : Number = UtilFunction.random(0,30,1);
                var randEndx : Number = UtilFunction.random(startx-Framework.viewport.width/4,startx+Framework.viewport.width/4,1);
		var randEndy : Number = UtilFunction.random(starty-Framework.viewport.height/4,starty Framework.viewport.height/2,1);
				
		//30 개의 경우중 0~26까지는 코인을 생성합니다
		if(randomNumber>=0 && randomNumber < 27)
		{
			_itemVector.push(new Item(GameTexture.coin, 30, startx, starty, randEndx, randEndy, ObjectType.ITEM_COIN,_stage));
				}
		//30 개의 경우중  27만 하트를 생성합니다
		else if(randomNumber==27)
		{
			_itemVector.push(new Item(GameTexture.heart, 30, startx, starty, randEndx, randEndy, ObjectType.ITEM_HEART,_stage));
		}
		//나머지 경우에서 젤리를 생성합니다.
		else
		{
			_itemVector.push(new Item(GameTexture.power, 30, startx, starty, randEndx, randEndy, ObjectType.ITEM_POWER,_stage));
		}
	}
}

* 랜덤 개수 만큼 랜덤 확률에 따라 아이템 종류 생성
```

***

3) 아이템 생성 위치

``` .actionscript
/**
 * Note @유영선 아이템이 지정된 위치까지 티어 오른 후 떨어 집니다.
 */		
private function autoMoving():void
{
	if(this.x < 0)
		this.x = 0;
	if(this.x > Framework.viewport.width - this.width)
		this.x = Framework.viewport.width - this.width;
			
	if(this.y < 0)
	{
				
	}
	if(_upFlag)
	{
		this.x -= _stepx;
		this.y -= _stepy;
				
		if(this.y <= _endy)
			_upFlag = false;
	}
			
	else
	{
		this.x -= _stepx/2;
		this.y += _stepy;
	}
	if(this.y >= Framework.viewport.height)
	{
		if(_stage.getChildIndex(this) != -1)
			_stage.removeChild(this,true);
	}
				
}

* 아이템은 적이 죽은 위치를 기준으로 생성 됩니다.
* 생성된 아이템은 위로 랜덤 값만큼 상승하고 떨어집니다.
```

4) 아이템의 획득

``` .actionscript
/** 
 * 아이템의 상태에 따라 그 상태에 맞는 결과를 적용합니다.
 */		
public override function render():void
{
	super.render();
			
	if(GameSetting.instance.pause) return;
			
	switch(this.objectType)
	{
		case ObjectType.ITEM_COIN_COLLISON:
		{
			_stage.removeChild(this);
			this.dispose();
			PlayerState.sGoldCount+=1;
			break;
		}
					
		case ObjectType.ITEM_HERAT_COLLISON:
		{
			_stage.removeChild(this);
			this.dispose();
			PlayerState.sPlayerHeart++;
			PlayerState.sTotalHeart++;
			break;
		}
					
		case ObjectType.ITEM_POWER_COLLISON:
		{
			_stage.removeChild(this);
			this.dispose();
			PlayerState.sPlayerPower++;
			PlayerState.sTotalPower++;
			break;
		}
	}
	if(this)
		autoMoving();
}

*아이템과 플레이어가 충돌하면 그에 맞는 아이템 중류에 따라 플레이어스테이드 값을 증가시킵니다.
```

 