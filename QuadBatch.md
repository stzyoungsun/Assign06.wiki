- 동일한 텍스쳐를 사용하는 디스플레이 객체들을 모아 한 번에 렌더링 버퍼에 업로드하는 클래스
- 모든 디스플레이 객체들의 render 메서드는 QuadBatch의 render 메서드를 호출하게 되어있다.

1) 버퍼 생성
``` .actionscript
/**
 * Vertex 버퍼를 생성하고 벡터 데이터를 업로드하는 메서드
 */
private function createBufferData():void
{
	// 버퍼 데이터 설정
	_vertexBuffer = Framework.painter.context.createVertexBuffer(this.capacity * 4, 5);
	_vertexBuffer.uploadFromVector(_vertexData, 0, this.capacity * 4);
			
	_indexBuffer = Framework.painter.context.createIndexBuffer(this.capacity * 6);
	_indexBuffer.uploadFromVector(_indexData, 0, this.capacity * 6);
			
	_syncRequired = false;
}
```
2) 버퍼 확장
``` .actionscript
/**
 * 현재 Quad를 수용할 수 있는 크기를 증가시키는 메서드
 */
public function expand():void
{
	var oldCapacity:int = this.capacity;
	this.capacity = oldCapacity < 8 ? 16 : oldCapacity * 2;
	destroyBuffers();
	_syncRequired = true;
}
* 현재 버퍼가 수용할 수 있는 크기를 증가시킨다.

public function set capacity(value:Number):void
{
	_vertexData.length = value * 20;
	_indexData.length = value * 6;
	_capacity = value;
}
* raw데이터를 담는 벡터들의 크기를 증가시킨다

/**
 * Vertex, Index 버퍼에 업로드 된 데이터를 해제하는 메서드. 
 */
private function destroyBuffers():void
{
	if(_vertexBuffer)
	{
		_vertexBuffer.dispose();
		_vertexBuffer = null;
	}
			
	if(_indexBuffer)
	{
		_indexBuffer.dispose();
		_indexBuffer = null;
	}
}
* 버퍼를 확장시킬 때, 이전에 존재하는 데이터를 모두 제거하는 역할을 한다.

/**
 * 버퍼의 데이터를 갱신하는 메서드 
 */
private function syncBuffers():void
{
	// _vertexBuffer가 null이면 buffer를 생성 후 벡터 데이터 업로드
	if (_vertexBuffer == null)
	{
		createBufferData();
	}
		// 이미 존재한다면 벡터 데이터만 업로드해서 갱신
	else
	{
		_vertexBuffer.uploadFromVector(_vertexData, 0, this.capacity * 4);
		_syncRequired = false;
	}
}
* _syncRequired 변수가 true이면 실행되는 메서드. if문에 따라서 버퍼를 새로 생성하거나 혹은 이미 존재하는 버퍼에 데이터만 갱신한다.
```
3) 배칭 데이터 추가
``` .actionscript
/**
 * Quad 객체를 Batching하는 메서드 
 * @param quad - Batch하려는 Quad 객체
 * @param texture - Quad에 적용하려는 Texture 객체
 * @param modelViewMatrix - Quad 객체의 모델 뷰 매트릭스. 버텍스 데이터를 설정하기 위해 사용
 */
public function addBatch(quad:Quad, texture:FwTexture, modelViewMatrix:Matrix):void
{
	if(_numQuads == 0)
	{
		_texture = texture;
		_vertexData = new Vector.<Number>();
		_indexData = new Vector.<uint>();
	} -> 배치를 처음 설정할 때만 실행된다. 
	
	if(_numQuads + 1 > this.capacity)
	{
		expand();
	}
	* 배칭될 쿼드의 수가 현재 용량과 같아지면 버퍼의 크기를 증가시킨다.
			
	var indexOffset:int = _numQuads * 6;
	var base:int = _numQuads * 4;
	_indexData[indexOffset++] = base;
	_indexData[indexOffset++] = base + 1;
	_indexData[indexOffset++] = base + 2;
	_indexData[indexOffset++] = base + 1;
	_indexData[indexOffset++] = base + 3;
	_indexData[indexOffset++] = base + 2;
	* 인덱스 데이터를 생성한다. 인덱스 데이터는 [0, 1, 2, 1, 3, 2] 이며, 배칭될 쿼드가 증가할 수록 offset이 증가한다. 

	var vertexOffset:int = _numQuads * 20;
	for(var i:int = 0; i < 20; i++)
	{
		_vertexData[vertexOffset + i] = quad.vertexData[i];
	}
	* 쿼드 객체의 VertexData를 복사한다.

	var x:Number = _vertexData[vertexOffset];
	var y:Number = _vertexData[vertexOffset + 1];
	var uvRegion:Rectangle = texture.uvRegion;
	
	* 아래 하드코딩된 구문은 각 정점데이터를 변환 행렬 값을 적용해서 갱신하는 역할을 한다.
	* VertexData의 format은 [X, Y, Z, U, V]로 구성되어 있다.
	* 한 쿼드의 정점이 4개이므로 4번 반복된다.
	* 쿼드의 VertexData는 uv값이 적용되어 있지 않기 때문에 텍스쳐의 uv값을 가져와 적용시킨다.
	_vertexData[vertexOffset++] =  x * modelViewMatrix.a + modelViewMatrix.c * y + modelViewMatrix.tx;
	_vertexData[vertexOffset++] =  modelViewMatrix.d * y + modelViewMatrix.b * x + modelViewMatrix.ty;
	vertexOffset++;
	_vertexData[vertexOffset++] = uvRegion.left;
	_vertexData[vertexOffset++] = uvRegion.top;
			
	x = _vertexData[vertexOffset];
	y = _vertexData[vertexOffset + 1];
	_vertexData[vertexOffset++] =  x * modelViewMatrix.a + modelViewMatrix.c * y + modelViewMatrix.tx;
	_vertexData[vertexOffset++] =  modelViewMatrix.d * y + modelViewMatrix.b * x + modelViewMatrix.ty;
	vertexOffset++;
	_vertexData[vertexOffset++] = uvRegion.right;
	_vertexData[vertexOffset++] = uvRegion.top;
			
	x = _vertexData[vertexOffset];
	y = _vertexData[vertexOffset + 1];
	_vertexData[vertexOffset++] =  x * modelViewMatrix.a + modelViewMatrix.c * y + modelViewMatrix.tx;
	_vertexData[vertexOffset++] =  modelViewMatrix.d * y + modelViewMatrix.b * x + modelViewMatrix.ty;
	vertexOffset++;
	_vertexData[vertexOffset++] = uvRegion.left;
	_vertexData[vertexOffset++] = uvRegion.bottom;
			
	x = _vertexData[vertexOffset];
	y = _vertexData[vertexOffset + 1];
	_vertexData[vertexOffset++] =  x * modelViewMatrix.a + modelViewMatrix.c * y + modelViewMatrix.tx;
	_vertexData[vertexOffset++] =  modelViewMatrix.d * y + modelViewMatrix.b * x + modelViewMatrix.ty;
	vertexOffset++;
	_vertexData[vertexOffset++] = uvRegion.right;
	_vertexData[vertexOffset++] = uvRegion.bottom;
			
	_numQuads++; 
	* 배칭된 쿼드의 갯수 증가
}
```

4) 배칭 데이터 구분
``` .actionscript
/**
 * 다음 배치대상을 포함시킬지 말지 결정하는 메서드 
 * @param texture - 검사 대상의 FwTexture 객체
 * @return 배칭대상은 false 반환, 배칭하지 않으면 true를 반환한다.
 */
public function isStateChange(texture:FwTexture):Boolean
{
	* 현재 배칭된 쿼드 수가 MAX_NUM_QUADS일 경우 배칭하지 않는다.
	if (_numQuads + 1 > MAX_NUM_QUADS) return true;
	else if (_texture != null && texture != null)
	{
		* 현재 _texture에 저장된 텍스쳐 객체와 검사될 대상의 텍스쳐 객체의parent가 둘 다 null이면 배칭하지 않는다.
		if(_texture.parent == null && texture.parent == null) return true;
		* parent가 동일하면 배칭한다. (false 반환)
		else return _texture.parent != texture.parent;
	}
	else return true;
}
```

5) 렌더링
``` .actionscript
public function render(mvpMatrix:Matrix3D):void
{
	var painter:Painter = Framework.painter;
	var context:Context3D = painter.context;
			
	if (_syncRequired) syncBuffers();
	* 버퍼 데이터 갱신이 필요한 경우 syncBuffers 호출
		
	painter.setDefaultBlendFactors(true);
			
	// 쉐이더 프로그램 설정
	context.setProgram(painter.imageProgram);
	// Vertex 프로그램에서 사용될 변수를 위해 버퍼 등록
	context.setVertexBufferAt(0, _vertexBuffer, 0, Context3DVertexBufferFormat.FLOAT_3);	// va0
	context.setVertexBufferAt(1, _vertexBuffer, 3, Context3DVertexBufferFormat.FLOAT_2);	// va1
	// Vertex, Fragment 프로그램에서 사용될 상수 설정
	context.setProgramConstantsFromMatrix(Context3DProgramType.VERTEX, 0, mvpMatrix, true);	// vc0
	context.setProgramConstantsFromVector(Context3DProgramType.FRAGMENT, 0, new <Number>[1.0, 1.0, 1.0, 1.0], 1);	// fc0
	// 텍스쳐 설정
	context.setTextureAt(1, _texture.baseTexture);	// ft1
			
	// Index Buffer의 설정에 따라서 삼각형을 그리기
	context.drawTriangles(_indexBuffer, 0, _numQuads * 2);
	
	* 드로우콜 증가
	painter.drawCount++;
			
	// 버퍼 비우기
	context.setVertexBufferAt(0, null);
	context.setVertexBufferAt(1, null);
	context.setTextureAt(1, null);
}
```