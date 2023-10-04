넣으실 곳에
ChatButton 임포트 해주시고 각자 스타일 커스텀 하시면 됩니다.
backgroundColor, color, padding, fontSize, borderRadius 이렇게 커스터 하실 수 있으시고 token하고 chatUserId 주시면 됩니다.

예시
```
import ChatButton from '@/path/ChatButton';

function SomeComponent() {
  return (
    <div>
      {/* 다른 컴포넌트나 내용들... */}
      <ChatButton 
        token="사용자의 토큰"
        chatUserId="대화할 사용자의 아이디"
        backgroundColor="red" 
        color="black"
        padding="10px"
        fontSize="18px"
        borderRadius="5px"
      />
    </div>
  );
}
```
