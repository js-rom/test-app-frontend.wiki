# Iteration 2

- story: Questionaire Management (CRUD)
- Main actor: Admin

❓ ¿Alguna vez te has encontrado con un componente Angular que empieza simple... pero pronto se convierte en una maraña de ifs, flags y estados imposibles de mantener?

Estaba desarrollando un componente que es un cuestionario tipo test, concretemente estaba centrado en la creación de dichos cuestionarios con sus preguntas y diferentes opciones de respuesta.

Opté por la estrategia de ir añadiendo cada pregunta a un crud en memoria para finalmente enviar el nuevo cuestionario junto a todas sus preguntas al backend para crear el objeto y persistirlo. Hasta Aquí todo 👌

😵‍💫 EL problema vino luego. 

Una vez creados queria dar al usuario la posibilidad de poder editarlos para añadir, editar o eliminar preguntas, pero claro... ya no estoy trabajando en memoria sino que necesito comunicarme con el backend usando esta vez el servicio http y todos los métodos del componente que trabajaban con el crud en memoria ya no me servían... Por lo que me encontré ante una encruzijada:

❌ Duplicar el componente para que el segundo trabaje con el servicio http.
❌ Reutilizar el componente pero introducir en cada método un if que haga una cosa u otra dependiendo si es un escenario de creación o de edición ( memoria o http).

Llegué a dos posibles soluciones:

❓ Volver a cargar en el crud en memoria todos los objetos recuperados del backend y volver a persitrlo todo al acabar la edición. No me terminaba de cuadrar esta solución porque perdía cohesión , 🚧 el componendte sería responsable de varios asuntos...

✅ Utilizar el Patrón Estado. 

Finalmente decidí que la solución mas limpia era implementar un patrón estado. De esta manera, el componente solo se responsabiliza de delegar la realización de cada operación a diferentes objetos estado (escenarios), que se responsabilizan por separado del algoritmo a seguir para realizar cada actividad dependiendo del estado del componente 
(creación/memoria o edición/http).


![class-diagram](https://github.com/user-attachments/assets/442bf2ea-699b-415d-b6e8-0d26153bb685)

[class-diagram.txt](https://github.com/user-attachments/files/20353798/class-diagram.txt)
