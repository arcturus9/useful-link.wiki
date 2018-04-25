* 드레이크 방정식, 페르미 역설  
https://ko.wikipedia.org/wiki/%EB%93%9C%EB%A0%88%EC%9D%B4%ED%81%AC_%EB%B0%A9%EC%A0%95%EC%8B%9D  
https://ko.wikipedia.org/wiki/%ED%8E%98%EB%A5%B4%EB%AF%B8_%EC%97%AD%EC%84%A4  

* n년전 (t세대 전, N=t*20년[1세대]) N명의 population중에 나의 DNA에 영향을 준 직계조상의 비율 p(t) = ? 
(ex> 600년전, 세종대왕이 나의 직계조상일 확률 p=? ) 
  
N(t)	t시점의 인구 N(t)				  
C(t)	N(t)중에서 연결된 숫자 C(t)   [ 나머지는 D(t) + C(t) = N(t) ]  
C(t) = F( C(t-1), N(t-1), N(t) )   함수 F를 구하는 것이 목적임  [ p = C(t) / N(t) ]  
g(t) = N(t) / N(t-1)	인구변화율     
==> C(t) = F( C(t-1), N(t-1), g(t) )  
==> C(t) = 2* C(t-1)	C(t-1)이 작을 경우(쉬운 case)  
h(t)	자손이 없을 확률	  
C(t) = F( C(t-1), N(t-1), g(t), h(t) )	  
d(t)	다음세대에 중복될 확률    
==> C(t) = (2 - h(t) - d(t) ) * C(t-1)  
  
http://personales.upv.es/sfelena/Nature%20Rev.%20Genetics%202.pdf  
https://pdfs.semanticscholar.org/5455/90ff658af9a507f184be9c1240fb3a91350f.pdf  
https://www.ncbi.nlm.nih.gov/pmc/articles/PMC1688919/pdf/9606132.pdf  


* 페르미-디락 통계  
https://m.blog.naver.com/PostView.nhn?blogId=pro_000&logNo=220845116542&proxyReferer=https%3A%2F%2Fwww.google.co.kr%2F  


