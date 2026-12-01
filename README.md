backend is human (you probably could tell lol)

frontend is ai

MUSIC FOUND ON PIXABAY BY PENGUIN MUSIC

Function Draft:

def short(bal, price, amount, bush, cover, slot): #bush to be TRUE or FALSE
  if bush is True:
    if bal > price * amount * 0.8:
      index = [slot, price, amount]
    else:
      index = None
    return bal, index

  if bush is False:
    bal += (price * amount) - (cover * amount)
    index = []
    if bal < 0:
      bal = 0
    return bal, index
  
