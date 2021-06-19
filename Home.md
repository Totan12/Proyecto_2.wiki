# ** Introducción **
Para este proyecto se nos pide desarrollar un nuevo producto para la organización en la que 
trabajo, y se nos dio la tarea de crear una aplicación de prueba para poder comprobar las capacidades del producto

 Mientras se desarrolla dicha aplicación,
la organización decide que sería conveniente realizar otra aplicación similar. Las pruebas a
realizar tienen el propósito de evaluar el desempeño en escenarios en que la cantidad de
elementos en pantalla es mayor, y no saben si esto puede tener un efecto significativo sobre
el desempeño en comparación a otros computadores similares.
Para el momento en que los requisitos para esta nueva aplicación de prueba son definidos,
usted ya ha terminado la primera aplicación. Se considera que su experiencia le permitiría
completar la nueva aplicación más rápidamente que otro de los trabajadores disponibles, por
lo cual se le asigna a usted esta tarea. Se le provee la siguiente especificación de requisitos a
cumplir.

**# Secciones de código importantes**

Esta parte del código es la encargada del movimiento de la nave principal:

def update(self):

        #Velocidad inicial
        self.velocidad_x = 0
        self.velocidad_y = 0

        #teclas pulsadas
        teclas = pygame.key.get_pressed()

        #mover izquierda
        if teclas[pygame.K_LEFT]:
            self.velocidad_x = -10
        #mover derecha
        if teclas[pygame.K_RIGTH]:
            self.velocidad_x = 10
        #mover arriba
        if teclas[pygame.K_UP]:
            self.velocidad_y = -10
        #mover abajo
        if teclas[pygame.K_DOWN]:
            self.velocidad_y = 10
        
        #Actualizar velocidad
        self.rect.x += self.velocidad_x
        self.rect.y += self.velocidad_y

        #limita margen izquierdo
        if self.rect.left < 0:
            self.rect.left = 0
        #limita margen derecho
        if self.rect.right > ANCHO:
            self.rect.right = ANCHO
        #limita margen arriba
        if self.rect.top < 0:
            self.rect.top = 0
        #limita margen abajo
        if self.rect.bottom >ALTO:
            self.rect.bottom = ALTO

También se presenta la parte del código la cual se encarga del movimiento de los meteoritos

def update(self):
        #Actualizar velocidad
        self.rect.x += self.velocidad_x
        self.rect.y += self.velocidad_y

        #limita margen izquierdo
        if self.rect.left < 0:
            self.velocidad_x +=random.randrange(7, 10)
        #limita margen derecho
        if self.rect.right > ANCHO:
            self.velocidad_x -=random.randrange(7, 10)
        #limita margen arriba
        if self.rect.top < 0:
            self.velocidad_y +=random.randrange(7, 10)
        #limita margen abajo
        if self.rect.bottom >ALTO:
            self.velocidad_y  -=random.randrange(7, 10)

Esta parte del código es el movimiento de un obstáculo el cual se agregó para aumentar el nivel de dificultad para el nivel 2

def update(self):
	self.rect.y += self.speedy
	if self.rect.top > ALTO + 10 or self.rect.left < 10 or self.rect.right > ANCHO + 10:
		self.rect.x = random.randrange(ANCHO)
		self.rect.y = random.randrange(1,10)
		self.speedy = 15

También para el nivel 3 se agregó pero en diferente dirección

def update(self):
	self.rect.x += self.speedx
	if self.rect.top > ANCHO + 10 or self.rect.right < 10 or self.rect.right > ANCHO + 10:
		self.rect.y = random.randrange(ALTO)
		self.rect.x = random.randrange(1,10)
		self.speedx = 15




# **Resultados**
Se muestra los niveles del juego

* En el nivel 1 Todos los meteoritos rebotan en la pantalla
* En el nivel 2 aparte de los meteoritos caer objetos verticalmente
* En el nivel 3 es igual que el nivel dos, pero también salen objetos horizontalmente

En el siguiente link se pueden observar los resultados gráficos del código
Link: file:///C:/Users/jonat/OneDrive/Escritorio/Imagenes%20juego.pdf

