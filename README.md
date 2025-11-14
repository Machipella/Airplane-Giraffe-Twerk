# Airplane-Giraffe-Twerk
Generally, what it says it does😂..enjoy!
import time
import os

# Clears the screen (Windows + Linux/Mac)
def clear():
    os.system('cls' if os.name == 'nt' else 'clear')

# Plane frames (two slightly different ones for animation)
plane1 = r"""
           __|__
    --@--@--(_)--@--@--
"""

plane2 = r"""
            \ | /
    --@--@---(_)---@--@--
"""

# Giraffe twerking frames 😭🔥
giraffe1 = r"""
        /^_^\
       /     \
   ___/ (•_• ) \
  /   \_(   )_/  
       (   )     
       // \\  
"""

giraffe2 = r"""
        /^_^\
       /     \
   ___/ (•_• ) \
  /   \_(   )_/  
       (    )\    
       //   \\ 
"""

while True:
    clear()
    print(plane1)
    print(giraffe1)
    time.sleep(0.5)

    clear()
    print(plane2)
    print(giraffe2)
    time.sleep(0.5)
