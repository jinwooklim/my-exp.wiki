Reference : https://sanghyu.tistory.com/3  

Pytorch  
view : 붙어있는 dimention을 땔 때 사용한다 (B*T, C) -> (B, T, C) // (contiguous)  
permute , transpose : 이미 나뉘어져 있는 tensor의 axis를 바꿀 때 사용한다 (B, T, C) -> (T, B, C) // non-contiguous  
permute, transpose는 non-contiguous 하다 (붙어 있는 값이, 메모리 레벨에서는 서로 붙어 있지 않다는 뜻)  
따라서, permute, transpose이후 contiguous()를 사용해주면 좋다.  