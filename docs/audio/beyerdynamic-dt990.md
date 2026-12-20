# Diagnóstico de Beyerdynamic DT 990

Aplicable a los DT 990 y DT 990 PRO con cable fijo y conector estéreo TRS. Confirmar la variante antes de comprar piezas.

## Pruebas sin abrir

1. Probar los auriculares en otra fuente de audio a volumen bajo. Retirar el adaptador de 6,35 mm, si lo hay, y probar directamente el jack de 3,5 mm.
2. Desconectar los auriculares de todo equipo. Configurar el multímetro en modo resistencia (si no tiene autorango, elegir un rango que cubra la resistencia prevista).
3. Tocar entre sí las puntas para verificar que la lectura se acerca a cero.
4. Medir los tres pares de contactos del conector, evitando cortocircuitarlos accidentalmente.
5. Repetir las mediciones flexionando suavemente el cable cerca del jack, sin forzarlo.

## Conector estéreo TRS

| Contacto | Señal |
|---|---|
| Punta (T, Tip) | Izquierda |
| Anillo (R, Ring) | Derecha |
| Cuerpo (S, Sleeve) | Retorno común |

| Medición | Valor esperado en un circuito sano |
|---|---|
| T–S | Resistencia de CC del canal izquierdo |
| R–S | Resistencia de CC del canal derecho |
| T–R | Aproximadamente la suma de las resistencias de ambos canales |

La resistencia en corriente continua no es idéntica a la impedancia nominal (250 Ω, por ejemplo). Importa que las mediciones sean finitas, estables y similares entre canales equivalentes.

| Hallazgo | Hipótesis |
|---|---|
| OL en un canal | Interrupción en ese recorrido: cable, conexión, soldadura o bobina |
| OL en T–S y R–S, pero T–R finita | Posible interrupción del retorno común |
| Lectura que cambia al flexionar el cable | Posible falso contacto |
| Lectura muy cercana a cero | Posible cortocircuito |

Estas pruebas orientan el diagnóstico; no identifican por sí solas el punto exacto de la avería.

## Si hay que desmontar

- Localizar primero la guía o el despiece de la variante.
- Fotografiar y anotar conexiones y polaridades antes de desoldar.
- Proteger el transductor y evitar tocar su membrana; usar el mínimo calor necesario y ventilación.
- Si hace falta aislar el cable o transductor para medirlo, hacerlo con los auriculares desconectados.
- Comprobar continuidad, ausencia de cortocircuitos y resistencia de ambos canales antes de la prueba de sonido a volumen bajo.

## Registro de diagnóstico

Copiar este bloque a la issue de cada auricular:

```text
Modelo / variante:
Canales afectados:
Fuente de audio y adaptador:
T–S (Ω):
R–S (Ω):
T–R (Ω):
Resultado al mover el cable:
Hipótesis:
Siguiente paso:
```

## Repuestos originales

Referencias del fabricante para comprobar compatibilidad y precio cuando se localice el fallo:

- [Cable externo recto](https://europe.beyerdynamic.com/p/service-set-connecting-cord-3m)
- [Cable externo en espiral](https://europe.beyerdynamic.com/p/service-set-connecting-cord)
- [Cable interno de la diadema](https://europe.beyerdynamic.com/p/service-set-kabel-im-bugel)
- [Transductor DT 990 (elegir impedancia)](https://europe.beyerdynamic.com/p/system-dt-990-series)
- [Identificar impedancia en DT 880/990 Edition](https://support.beyerdynamic.com/hc/en-us/articles/201477311-How-can-I-tell-what-the-impedance-of-my-DT-880-990-Edition-is)

Consultar disponibilidad y precio antes de comprar. No hay un diagnóstico confirmado para ninguno de los dos auriculares.
