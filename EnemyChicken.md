1) 적 병아리의 모습  
![1] (http://i.imgur.com/0VRtrP2.png)

***

2) 병아리의 특징

* 2의 체력을 가짐 
* 사망시 랜덤위치로 분할

***

3) 사망시 랜덤위치로 분할 

``` .actionscript
public function devide() : void
{
	var randomx : Number = 0;
	var randomy : Number = 0;
			
	var randomCnt : int = UtilFunction.random(0,2,1);
	for(var i : int =0 ; i < randomCnt ; ++i)
	{
		randomx = UtilFunction.random(0,Framework.viewport.width - this.width/2, 1);
		randomy = UtilFunction.random(0 ,this.y, 1);
		_subChickenVector.push(new EnemyChicken(GameTexture.monsterChick, 10, _stage)); 
		_subChickenVector[i].addHPBar();
				
		_subChickenVector[i].x = randomx;
		_subChickenVector[i].y = randomy;
		
		_subChickenVector[i].width = Framework.viewport.width*4/25;
		_subChickenVector[i].height = Framework.viewport.width*4/25;
				
		_stage.addChild(_subChickenVector[i]);
	}	
}

* 사망시 랜덤 위치로 랜덤 개수 만큼 분할
* 사망 한 위치에 따른 랜덤 위치 설정
* 0 ~ 2 마리의 개수로 분할
```