1) 2라운드 보스 이미지  
![1] (http://i.imgur.com/0zcy1Q0.gif)
***

2) 사망시 분할 하는 보스

``` .actionscript
/** 
* 보스가 사망 했을 경우 특정 조건이 만족하기 전까지 2마리로 분열
*/		
public function devide() : void
{
	var randomx : Number = 0;
	var randomy : Number = 0;
	if(this.width < Framework.viewport.width/8)
	{
		return;
	}
	for(var i : int =0 ; i < 2 ; ++i)
	{
		randomx = UtilFunction.random(0,Framework.viewport.width - this.width/2, 1);

		var childBoss : TwoRoundBoss = new TwoRoundBoss(GameTexture.boss2, 10, maxBossHp/2, 
		new BulletManager(ObjectType.ENEMY_BULLET_IDLE, 100, GameTexture.bullet[8]), _stage);
				
		childBoss.start();
		childBoss.addHPBar();
		childBoss.width = this.width/2;
		childBoss.height = this.height/2;
				
		if(i == 0)
			childBoss.x = this.x;
		else
			childBoss.x = this.x + childBoss.width;
				
		childBoss.y = Framework.viewport.height*0.1;
				
		_stage.addChild(childBoss);
	}	
}

* 보스의 사망시 좌우로 분할
* 분할 된 보스는 분할 전보스의 체력의 절반을 할당
```

***

3) 미사일 부분

* 사용자에 움직임에 따라 발사하는 유도미사일 발사 (1 Round의 첫번째 패턴과 동일)