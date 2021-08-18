black 을 recursive 하게 적용한다.  

```bash
find . -type f -name "*.py" | xargs black 
```

당연하게 args를 같이 줘도 됨  

```bash
find . -type f -name "*.py" | xargs black --line-length 120  
```

black을 다른 linter 로 치환해도 가능하다.  
