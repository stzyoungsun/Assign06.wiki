1) 라운드 상태

``` .actionscript
this.objectType =                 //라운드의 상태에 따라 화면에 출력합니다.
ObjectType.ROUND_PREV;            //준비 시작 단계
ObjectType.ROUND_GENERAL;         //게임의 일반적인 상태 (적들이 출현) 
ObjectType.ROUND_BOSS_WARNING     //보스 경고창 화면의 출력
ObjectType.ObjectType.ROUND_BOSS  //보스 전 출력
ObjectType.ROUND_CLEAR            //라운드 클리어 창 출력
```

***

2) 세팅

``` .actionscript
 RoundSetting.instance.roundObject[roundNum];

* Json 형태의 xml에 작성 되어 있는 라운드 상태를 이용하여 화면에 각각 라운드에 맞는 화면을 출력
```

***

3) 적들의 출현

``` .actionscript
private function roundSetting(roundString : String, speedString : String):void
{
	var tempArray : Array;
	tempArray = roundString.split(",");
			
	for(var i : int = 0; i < 5; i++)
		_randomArray[i] = Number(tempArray[i]);
			
	EnemyObject.sSpeed = Number(speedString);
	tempArray = null;
}

* 적들의 번호 (0 ~ 4)를 RoundSetting.instance.roundObject Json에서 파싱 해온 값들을 이용하여 저장
* UtilFunction.shuffle 배열 인덱스를 랜덤하게 썩는 함수를 이용하여 적들의 배열을 랜덤하게 조절
```

***

3) 적들의 등장의 조절

``` .actionscript
private function checkEnemy():Boolean
{
	if(_enemyLine.enemyVector)
	{
		for(var i:Number = 0; i < _enemyLine.enemyVector.length; i++)
		{
			if(_enemyLine.enemyVector[i].objectType != ObjectType.ENEMY_REMOVE)
			{
				return false;
			}
		}
	}
	return true;
}

* 모든 적들이 지움 상태일 경우 true를 반환하여 새로운 적을 draw하는 함수를 호출
```

***

4) 라운드 클리어

``` .actionscript
protected function onNextClick(event:TouchEvent):void
{
	if(event.touch.phase == TouchPhase.ENDED)
	{
		this.dispose();
				
		SceneManager.instance.sceneChange();
		clearStarCheck();
		(Framework.sceneStage as SelectView).initView();
	}
}

* 라운드 클리어시 아이템 재화 획득률에 따라 별을 부여하고 씬매니져를 이용하여 씬의 변경
```