- 프레임워크 내에서 화면에 출력할 장면을 관리하기 위한 클래스
- 장면을 관리하는 벡터 객체가 있으며, 벡터 객체에 push, pop을 하며 장면을 전환시킨다.
- 싱글턴 패턴을 적용했다.

1) 장면 입력
``` .actionscript
/**
 * @param scene - Vector 객체에 저장할 Scene 객체 (Sprite)
 */
public function addScene(scene : Sprite) : void
{
	_sceneVector.push(scene);
}
```
2) 장면 변화
``` .actionscript
/**
 * _sceneVector에 저장된 Scene을 현재 렌더링할 Scene으로 바꿔줌
 */
public function sceneChange() : void
{
	Framework.sceneStage = _sceneVector.pop();
}
```