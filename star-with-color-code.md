import turtle

color=('red','blue','green','yellow','orange')
t=turtle.Turtle()
screen=turtle.Screen()
screen.bgcolor("black")
t.speed(30)
for i in range(100):
    t.color(color[i%3])
    t.forward(i*4)
    t.left(150)
    t.width(2)
![output](C:\Users\Nethra KV\OneDrive\Pictures\Screenshots\gar.png)
