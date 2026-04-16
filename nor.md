Compuerta NOR de 16 bits con Registro
¿Qué hace este circuito?
Toma dos datos de 16 bits, les aplica la operación lógica NOR (invierte los resultados de un OR) y guarda ese resultado final en una memoria.

¿Para qué sirve en un procesador real?
Detectar ceros (Zero Flag): Se usa un NOR para revisar si todos los bits de un resultado son cero. Esto le sirve al procesador para tomar decisiones (ejemplo: la instrucción beq).

Es universal: Sabiendo usar la compuerta NOR, se puede construir literalmente cualquier otra parte de una computadora.

Decisiones de diseño en CircuitVerse
Para que el circuito quede limpio y fácil de entender, lo armé así:

Buses de datos: Configuré las entradas y la compuerta a 16 bits (Bit Width: 16). Así viaja todo por un solo cable grueso y no tuve que cablear 32 pines a mano.

Registro unificado: En lugar de poner 16 Flip-Flops individuales y complicarla con divisores (splitters), usé un solo D Flip-Flop configurado en 16 bits. Funciona igual y ahorra espacio.

Control por Reloj: Le conecté un Clock al Flip-Flop. Esto asegura que el dato se guarde en la memoria solamente cuando llega el pulso, imitando cómo funciona la sincronización en una CPU real.
