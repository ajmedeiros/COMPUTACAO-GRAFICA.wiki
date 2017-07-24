***
### Contexto
Você é o piloto da nave Quad 45FG e está numa missão espacial de reconhecimento dos planetas vizinhos à Terra e documentar a gravidade dos cometas que podem colidir com a Terra, enquanto outros astronautas exploram a Lua.

***

### O Projeto  
A cena retrata um universo fictício (bem fictício!), onde você controla uma nave pelo espaço. Há 9 câmeras distintas, sendo a primeira a câmera da nave e a 9ª a câmera que se move segundo uma curva de bézier. As estrelas são apensa para melhor imersão, foram feitas através de um método extraído do exemplo de controle de vôo do Three.js.

***

### Os Objetos  
* Nave: É um objeto (.obj) carregado da memória, a textura (.mtl) foi toda modificada. É controlada pelo controle de vôo (adaptado) do Three.js  
https://free3d.com/3d-model/quad-45fg-transport-73902.html
* Planetas: A Terra é um objeto (.obj), que são duas esferas, a esfera maior recebe a textura das nuvens e é transparente, para simular a atmosfera, já a parte menor recebe a textura da imagem da Terra mesmo.  
O planeta Quom é uma esfera simples (THREE.SphereGeometry) com a textura de um planeta qualquer (imagem do google).  
O planeta Magnus é uma esfera simples também, porém, sua textura é feita de shader e iluminação próprios (São do Three.js, com alterações) simulando um efeito de lava.
* Estrela: A estrela é uma PointLight (emite luz para todos os lados) e, para simular um Sol, usamos o LensFlare do Three.js, que texturiza a luz e dá um efeito de estar passando por um material mais refletivo.  
* Lua: A Lua da Terra é um .obj com uma textura carregada de imagem, as outras duas são esferas simples (geometrias) com textura carregada de imagem também. No caso da lua do planeta Magnus (lava), o mapa normal da textura é também uma imagem, para realçar as partes mais claras.  
* Cometas: Os cometas são .obj com textura de imagem.   
https://free3d.com/3d-model/low-poly-rock-4631.html
* Astronautas: .obj com textura própria (imagens para cada parte do modelo). São 4 astronautas "orbitando" a Lua da Terra    
https://nasa3d.arc.nasa.gov/detail/astronaut  
* Monstro: o monstro que habita o planeta Quom é do tipo .collada, mas está dentro do monster.js, para ser carregado diretamente pelo JSONLoader, método interno do Three.js. A animação do mesmo está toda definida no monster.js, sendo necessário apenas atualizar os frames. (mixer.update)
***

### Exigências da disciplina
* Curva de Bézier: A câmera 9 viaja a cena segundo uma curva de bézier com pontos
(-15000, 0, 0), (0, 15000, 0), (0, 0, 15000), (15000, 0, 0);       
* Textura em obj: Terra, Lua da Terra, Monstro, Astronautas, Nave, Cometas;  
* Textura em obj simples: Planeta Quom, Lua de Quom, Lua de Magnus;  
* Shader próprio: Planeta Magnus (fragmentShader, vertexShader);  
* Posições da câmera: São 9 câmeras, uma que acompanha a nave, três em posições gerais, uma em cada astronauta e uma que segue a curva de bézier;  
* Interação: WASD, Setas/Mouse, QE, RF, 1..9, +-, backspace;
* Objeto articulado: Monstro no planeta Quom (na parte de "cima");  
![Visualização dos astronautas na Lua, e atrás está a Terra](http://i.imgur.com/DL97FBz.png)  
![Monstro no planeta Quom](http://i.imgur.com/SeOtK2w.png)  