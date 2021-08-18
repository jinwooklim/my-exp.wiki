black 을 recursive 하게 적용한다.  

```bash
find . -type f -name "*.py" | xargs black 
```

black을 다른 linter 로 치환해도 가능하다.  
