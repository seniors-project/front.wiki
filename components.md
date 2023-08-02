# 모달 컴포넌트 사용법

사용하려는 페이지 컴포넌트에 

import Modal from '@/components/Modal'; 해주시고

사용하려는 위치에 넣어서 사용하시면 됩니다
<Modal
          isOpen={isOpen}
          onClose={() => setIsOpen(false)}
          size={{ width: '500px', height: '400px' }}> // 이렇게 사이즈 설정 하시고
<h1>Hello, world!</h1> //안에 내용 넣으시면 됩니다
</Modal>
예시)
import Modal from '@/components/Modal';

function test() {
const [isOpen, setIsOpen] = useState(false);

return (
<div>
        <button onClick={() => setIsOpen(true)}>Open modal</button>
        <Modal
          isOpen={isOpen}
          onClose={() => setIsOpen(false)}
          size={{ width: '500px', height: '400px' }}>
          <ModalContents />
        </Modal>
      </div>
)
}