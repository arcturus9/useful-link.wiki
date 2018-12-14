
* DA(Data Architecture)와 DBA(Database Administrator)의 차이점   
http://dnrdl2001.tistory.com/1  


* DBA 직업군의 질이 떨어지고 있다  
http://linux.systemv.pe.kr/dba-%EC%A7%81%EC%97%85%EA%B5%B0%EC%9D%98-%EC%A7%88%EC%9D%B4-%EB%96%A8%EC%96%B4%EC%A7%80%EA%B3%A0-%EC%9E%88%EB%8B%A4/  

-----------------------------  

http://bcho.tistory.com/668  
Enterprise Architect (EA) Business Architecture를 포함한 전체 아키텍쳐 설계에 대한 책임을 진다. 비지니스 이해를 바탕으로 전체 아키텍쳐에 대한 큰 설계를 담당하며, 비지니스에 대한 이해를 바탕으로 장기적인 IT 전략 수립을 담당한다. EA의 특징중의 하나는, EA의 경우 단일 프로젝트 뿐만 아니라, 해당 회사의 앞으로의 비지니스 전략에 맞춰서 향후 모든 프로젝트에 대한 아키텍쳐에 대한 책임을 진다. 또한 SA,AA,TA,DA에 대한 통제 권한을 가지고 아키텍트 팀을 운용한다. 가끔 CIO와 혼동하는 경우가 있는데, CIO는 회사 내부의 IT 전략을 수립하고, IT 포트폴리오를 정의하고 수행한다는 관점에서 EA와 유사한 면이 있으나, 기술적인 면에서는 CIO와 EA의 부분이 겹칠 수 있으나 경영적인 측면에서는 다르다. CIO는 결정적으로 예산 집행권과 인사권을 가지고 있으며 설계 보다는 경영과 관리에 목적을 두는 반면, EA는 아키텍쳐 설계를 그 목적으로 한다.

Solution Architect (SA) 특정 솔루션에 대한 아키텍쳐를 설계한다. SA의 경우 프로젝트 내에 개발팀이 있을때, 해당 솔루션을 사용하는 모든 팀에 대한 아키텍쳐 설계를 담당한다.

Technical Architect (TA) 프로젝트 전체팀에 대한 하드웨어 및 네트워크 아키텍쳐를 설계한다.

Application Architect (AA) 애플리케이션에 대한 표준 가이드 및 아키텍쳐 구조를 담당한다. 팀 규모에 따라 대규모 팀인 경우 각 개발팀마다 AA를 배치하고, 소규모팀인 경우에는 프로젝트 전체팀에 대해서 애플리케이션 아키텍쳐 설계를 담당한다.

Data Architect (DA) 프로젝트 전체팀테 대해서 데이타 아키텍쳐 설계를 담당한다.

Global Architect (GA) [Optional] 일반적인 프로젝트 팀 구조에서는 잘 존재하지 않는 역할이다. EA의 경우 사내에서 진행중인 모든 프로젝트에 대해서 관여해야 하고, 비지니스 전략 측면에서 접근을 하다보니 경영진과의 커뮤니케이션이나 의사 결정 과정에 참여가 많아지기 때문에 실제 아키텍쳐 설계 과정에 디테일하게 참여하기가 어렵고, 때로는 기술의 이해수준이 아주 디테일 하지 않은 경우가 있기 때문에, GA라는 역할을 둬서 SA,TA,DA,AA에 대한 통제 권한 부여하고 기술 중심의 System Architecture의 설계 하도록 한다. 프로젝트 팀의 PM/PL의 관계를 EA/GA 관계로 보면 된다. EA는 비지니스를 포함한 외부 대응이나 큰 그림에 신경 쓰고, GA는 기술 위주의 아키텍쳐 설계에 집중한다.

출처: http://bcho.tistory.com/668 [조대협의 블로그]
-----------------------------  

http://blog.b2en.com/173  
http://turtledaddy.tistory.com/79  

Enterprise Architect (EA)  
Solution Architect (SA)  
Technical Architect (TA) - Infra Architect    
Application Architect (AA)   
Data Architect (DA)  
Business Architect (BA)  
-----------------------------  

-----------------------------  




-----------------------------  

DA : 데이터 표준 관리, 데이터 구조 관리, 데이터 품질 관리 등의 업무를 수행  
DBA(data base administrator) : DBA의 가장 큰 역할은 안정적인 서비스 운영을 위한 데이터베이스 관리  
SE(System Engineer): 네트워크에 사용되는 제품을 만드는 개발자와 이를 실제로 설치하고 환경을 만들어주는 엔지니어  
QA(Quality Assurance) : 기업 제품의 각종 품질을 검사하고 관리하는 업무, 소프트웨어 최종 출시에 앞서 버그 및 오류 테스트를 통한 품질 보증  

-----------------------------  

AA -> 프레임워크, 공통설계자  
TA -> 네트워크 구성 (이중화 등) 및 OS 설치 WEB, WAS, DB 설치  
unix, linux, shell 능수능란 해야 TA 메인이 가능  
동네마다 이 용어가 좀 달라서 순수 공통설계자를 TA 라고도 함.  
QA -> 품질관리. 쉽게 말해 소스가 표준에 맞게 코딩됐는지 검사하는 사람  
SE -> TA 보다 작은 개념인데 회사마다 조금씩 범위는 다름, 네트워크+OS 이기도 하고 OS+WAS   
DBA -> DB 운영자  
DA -> DB 설계자, 마이그레이션 주관    

-----------------------------  

AA : Application Architecture  
QA : quality assurance(품질보증)  
PMO의 O는 Office  
QA : 품질관리( Quality assurance ). 주로 프로그램이나 문서의 검수를 합니다. 대부분 로직이나 내용보다는 룰( 규정 )을 지켰는지 봅니다. 초급 수준은 개발자보다 높지만 경력이 쌓여도 대우가 크게 개선되지 않죠.

-----------------------------  

https://okky.kr/article/174330   (2011년)  
AA, DA, TA, SA : XXX 설계자. (Application architecture, Data architecture, Technical Architecture, Software architecture.) DA의 경우 DBA관련으로 커리어 패쓰가 조금 다르지만 그 외엔 대부분 경력과 실력이 있는 개발자입니다. 특히 TA, SA의 경우 단가 맞춰주기 위해 만든 눈가리고 아웅하는 용도입니다. 공통 모듈이나 프레임워크, 3rd party solution 연계등의 일을 설계단계에서부터 하거나 문제가 있을 때 해결하는 일을 합니다. 은행권에서1300~1800정도의 대우를 받습니다.( 컨설팅보다 낮습니다. ) 
컨설팅은 다 아실테니 skip...
PMO : 프로젝트 관리조직. ( project management office ) 한글로 해석하면 PM과 뜻이 비슷해져서 공정관리자, 혹자는 갑의 친구라고 부르기도 합니다. 갑도 아니면서 갑노릇하죠. ㅋㅋ 하는 일은 PM불러서 깨고, 갑이랑 놀러다니고... 대형 프로젝트에나 있고요. 단가는 액센츄어에서 4800받는 것을 봤습니다.




* DA , DBA , SE , QA , AA , TA 의 역할  
https://okky.kr/article/267429  

* TA 와 AA는 업무  
https://okky.kr/article/357033?note=1133667  

* QA, AA 
