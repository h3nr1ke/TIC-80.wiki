## Sistema de coordenadas do TIC

TIC-80 possui um resolução nativa de 240 pixels de largura por 136 pixels de altura (aspect ratio de 30:17). Proporções são mantidas quando redimensionadas, portante, qualquer referência no código é considerada como uma resolução nativa "virtual", não importando se você está trabalhando com monitores 4K em full-screen.

As coordenadas, como na maioria dos dispositivos, iniciar no canto superior esquerdo da tela.

X indica a coordenada horizontal iniciando em 0 (lado esquerdo) até 239 (lado direito).
Y indica a coordenada vertical iniciando em 0 (topo) até 135 (base).

Aqui uma imagem para ilustrar:


![TIC coordinate](https://raw.githubusercontent.com/wiki/nesbox/tic.computer/images/coordinate.png)

e o código para ela:

``` lua
--Demonstração do sistema de coordenadas

function TIC()

 cls(0)

 --grid x
 for x=0,240,32 do
   line(x,0,x,136,8)
 end
 
 --grid y
 for y=0,136,32 do
   line(0,y,240,y,8)
 end
 
 --grid cross
 for x=0,240,32 do
  for y=0,136,32 do
   pix(x,y,6)
  end
 end
 
  --arrows
 line(8,8,210,8,6)
 line(210,8,210-6,8-2,6)
 line(210,8,210-6,8+2,6)
 
 line(8,8,8,120,6)
 line(8,120,8-2,120-6,6)
 line(8,120,8+2,120-6,6)

 --labels
 for x=0,240,64 do
  for y=0,136,64 do
   print('('..x..','..y..')',x+2,y+2)
  end
 end

 --reference
 print('(X,Y)',12,12)
end
```


