1) 모든 적들의 부모클래스

* this.objectType =  
* ObjectType.ENEMY_GENERAL   //적들의 일반 상태
* ObjectType.ENEMY_COLLISION //플레이어와 적의 충돌 상태
* ObjectType.ITEM_IDLE       //적이 사망하여 아이템을 뿌리는 상태
* ObjectType.ENEMY_REMOVE    //적이 끝까지 이동하여 사라진 상태

***

2) render()

``` .actionscript
/**
 *Note @유영선 몬스터가 죽어서 아이템이 되었을 경우에는 공통적인 부분 이므로 부모 클래스에서 처리합니다.
 */		
public override function render():void
{
	super.render();
			
	if(GameSetting.instance.pause) return;
			
	if(this.objectType == ObjectType.ENEMY_GENERAL)
	{
		this.showImageAt(0);
				
		if(this._pEnemyType == EnemyObjectUtil.ENEMY_DOG) (this as EnemyDog).shooting()
	}	
	else if(this.objectType == ObjectType.ENEMY_COLLISION)
	{
		this.objectType = ObjectType.ENEMY_GENERAL;
		enemyHP--;
		this.showImageAt(1);
				
		if(enemyHP == 0)
		{
			if(this._pEnemyType == EnemyObjectUtil.ENEMY_CHICK) (this as EnemyChicken).devide();
				
			if(this._pEnemyType == EnemyObjectUtil.ENEMY_PIG) (this as EnemyPig).shooting()
					
			this.objectType = ObjectType.ITEM_IDLE;
		}
	}
			
	//Note @유영선 적의 상태가 coin일 경우 적이 사망하여 재화를 뿌림
	switch(this.objectType)
	{
		case ObjectType.ITEM_IDLE:
		{
			var randomNumber : Number = UtilFunction.random(0, 5, 1);
			var item : ItemGroup = new ItemGroup(randomNumber,this.x, this.y,_stage);
			item.drawItem();
			this.x = -999;
			this.objectType = ObjectType.NONE;
			break;
		}
					
		case ObjectType.ENEMY_REMOVE:
		{
			_enemyHPbar.x = -999;
			break;
		}
					
		default:
		{
			autoMoving();
			_enemyHPbar.hpBarInit(this);
			_enemyHPbar.calcHP(_maxHP,_enemyHP);
		}
	}
}

* 적의 미사일 발사
* 적 충돌 처리
* 적의 움직임 처리
* 적 체력 게이지 관리
* 적 사망시 아이템 투척
```

***

3) 모든 부분이 보스와 비슷 ([BossObject] (https://github.com/stzyoungsun/Assign06/wiki/BossObject) 참고)