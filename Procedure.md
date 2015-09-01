Procedure
=========

  해당문서에서 작동방식을 구술로 설명한다.
  
1. 서비스 형태의 Wiki Engine의 제공.

  이는 Database가 포함된 형태로, Markdown의 Export나 Import를 할때, Github와 같은 형태의 서비스를 제공하는 것을 의미한다. (Pull Request, User Profile, ssh키의 동기화, Branch의 Merge 등등...) 다만 문제가 생기는 것은, 리소스에 대한 처리 방식이다. 문서에는 이미지, 영상, 오디오 등의 파일들이 쉽게 수정가능한 형태(txt)가 아니라, 등록과 변경의 추적에 여러움이 따른다.
  
  이 서비스의 형태는 다양한 기능이 따라올 수 있으며, Wiki Engine을 상속받은 구현 물도 가능하다. 다만, 이 경우에는 Wiki Engine이 가지는 기능에 대한 논의가 필요하다.

2. Standalone 형태의 제공

  이것은 Database가 없는 형태로, 개인이나, 소규모 작성 그룹을 위한 것이다. 인증은 공용화되어, 문서의 추적만 가능하다. Branch의 변경은 없고, 다른 Git 호스트 서비스의 도움이 필요하다.
  