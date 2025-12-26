import turtle
x=turtle.Turtle()
def square(angle):
   x.forward(100)
   x.right(angle)
   x.forward(100)
   x.right(angle)
   x.forward(100)
   x.right(angle)
   x.forward(100)
   x.right(angle+10)
for i in range(36):
   square(90)
   
<img width="1440" height="900" alt="Screenshot (1)" src="https://github.com/user-attachments/assets/2aa1004b-9eb6-43d9-93c9-20332b13e530" />
