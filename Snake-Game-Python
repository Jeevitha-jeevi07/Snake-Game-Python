import pygame
import random

#initialize pygame
pygame.init()

#screen size
WIDTH=600
HEIGHT=400
CELL=20

#colors
BLACK=(0,0,0)
GREEN=(0,255,0)
RED=(255,0,0)
WHITE=(255,255,255)

#create game window
screen=pygame.display.set_mode((WIDTH,HEIGHT))
pygame.display.set_caption("snake game")

#clock and font
clock=pygame.time.Clock()
font=pygame.font.Font(None,30)

#snake starting position
snake=[(100,100)]
direction="RIGHT"

#create food
food=(
    random.randrange(0,WIDTH,CELL),
    random.randrange(0,HEIGHT,CELL)
    )
score=0
running=True

while running:

    #check events
    for event in pygame.event.get():

        if event.type==pygame.QUIT:
            running=False

        if event.type==pygame.KEYDOWN:

            if event.key==pygame.K_UP:
                direction="UP"

            elif event.key==pygame.K_DOWN:
                direction="DOWN"

            elif event.key==pygame.K_LEFT:
                direction="LEFT"

            elif event.key==pygame.K_RIGHT:
                direction="RIGHT"

    #current head position
    x,y=snake[0]

    #move snake
    if direction=="UP":
       y-=CELL

    elif direction=="DOWN":
       y+=CELL

    elif direction=="LEFT":
       x-=CELL

    elif direction=="RIGHT":
       x+=CELL

    new_head=(x,y)

    #wall collision
    if x < 0 or x >= WIDTH or y < 0 or y >= HEIGHT:
        running=False

    #self collision
    if new_head in snake:
        running=False

    #add new head
    snake.insert(0,new_head)

    #food collision
    if new_head==food:
        score+=1
        food=(
           random.randrange(0,WIDTH,CELL),
           random.randrange(0,HEIGHT,CELL)
        )
    
    else:

        snake.pop()

    #draw background
    screen.fill(BLACK)


    #draw food
    pygame.draw.rect(screen,RED,
                 (food[0],food[1],CELL,CELL))


    #draw snake
    for part in snake:
        pygame.draw.rect(screen,GREEN,
                   (part[0],part[1],CELL,CELL))



    #display score
    text=font.render("score:" + str(score),True,WHITE)
    screen.blit(text,(10,10))


    pygame.display.update()

    #game speed
    clock.tick(10)


pygame.quit()







 


