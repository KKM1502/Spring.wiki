JavaScript 날짜시간 라이브러리
day.js

```html
<script src="https://cdn.jsdelivr.net/npm/dayjs@1.11.8/dayjs.min.js"></script>
<script>
dayjs().format('YYYY-MM-DD HH:mm:ss')
</script>
```

JSON < 변환 > Java Object
Gson
```script
Gson gson = new Gson();
//문자열 msg 를 chatDTO 오브젝트로 변환시켜준다.
gson.fromJson(msg, ChatDTO.class);
```
