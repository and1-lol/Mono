backend is human (you probably could tell lol)

frontend is ai

MUSIC FOUND ON PIXABAY BY PENGUIN MUSIC

Function Draft:

def short(bal, bush, info, cover): #bush to be TRUE or FALSE.    Info order: slot price amount collat
  if bush is True:
    collat = cover * info[2] * 0.6
    if bal > collat:
      bal -= colt
      index = [info[0], cover, info[2], collat]
    else:
      index = []
    return bal, index

  if bush is False:
    bal += (info[2] * info[1]) - (cover * info[1]) + info[3]
    index = []
    if bal < 0:
      bal = 0
    return bal, index
  
