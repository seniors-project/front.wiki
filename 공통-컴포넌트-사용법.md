# 모달 컴포넌트 사용법
```
import Modal from '@/components/Modal';

function test() {
const [isOpen, setIsOpen] = useState(false);

return (
<div>
        <button onClick={() => setIsOpen(true)}>Open modal</button>
        <Modal
          isOpen={isOpen}
          onClose={() => setIsOpen(false)}
          size={{ width: '500px', height: '400px' }}> // 이렇게 사이즈 설정 하시고
          <ModalContents />
        </Modal>
      </div>
)
}```