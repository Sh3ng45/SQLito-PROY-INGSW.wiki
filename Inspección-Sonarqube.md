Se utilizó Sonarcloud para la inspección del código. Se encontraron varias quality issues de las que destacan 2, "Refactor this function to reduce its Cognitive Complexity from 19 to the 15 allowed" y ""

---
### Refactor this function to reduce its Cognitive Complexity from 19 to the 15 allowed
Esta quality issue identifica un problema de complejidad cognitiva en una función dentro del archivo authContext.tsx. La complejidad cognitiva de esta función es de 19, lo cual supera el límite recomendado de 15. Esto indica que la función tiene demasiadas ramas o condiciones, haciéndola difícil de entender, leer y mantener. La recomendación es refactorizar la función para reducir su complejidad cognitiva al nivel aceptado (15 o menos), mejorando así la mantenibilidad y claridad del código. Esta quality issue posee un severidad Crítica, lo que indica que es altamente peligroso mantenerlo de esta manera.

![image](https://github.com/user-attachments/assets/44a9356f-c5c1-4ad6-addd-6830671d96e2)

### Why (Motivo por el cual Sonarcloud lo ha marcado como un problema)

Cognitive Complexity is a measure of how hard it is to understand the control flow of a unit of code. Code with high cognitive complexity is hard to read, understand, test, and modify.

As a rule of thumb, high cognitive complexity is a sign that the code should be refactored into smaller, easier-to-manage pieces.

Which syntax in code does impact cognitive complexity score?
Here are the core concepts:

Cognitive complexity is incremented each time the code breaks the normal linear reading flow.
This concerns, for example, loop structures, conditionals, catches, switches, jumps to labels, and conditions mixing multiple operators.
Each nesting level increases complexity.
During code reading, the deeper you go through nested layers, the harder it becomes to keep the context in mind.
Method calls are free
A well-picked method name is a summary of multiple lines of code. A reader can first explore a high-level view of what the code is performing then go deeper and deeper by looking at called functions content.
Note: This does not apply to recursive calls, those will increment cognitive score.
The method of computation is fully detailed in the pdf linked in the resources.

Note that the calculation of cognitive complexity at function level deviates from the documented process. Given the functional nature of JavaScript, nesting functions is a prevalent practice, especially within frameworks like React.js. Consequently, the cognitive complexity of functions remains independent from one another. This means that the complexity of a nesting function does not increase with the complexity of nested functions.

What is the potential impact?
Developers spend more time reading and understanding code than writing it. High cognitive complexity slows down changes and increases the cost of maintenance.

Exceptions
Cognitive complexity calculations exclude logical expressions using the || and ?? operators when applied within the context of default value code patterns.

```
function greet(name) {
    name = name || 'Guest';
    console.log('Hello, ' + name + '!');
}
```

### Where (Lugar de identificación del problema)

Problema identificado entre las líneas 82 y 135

```
setUser({ username: queryResponse.data.username });
  }, [queryResponse.data]);
  const authQuery = useCallback(
    async (path: string, username: string, password: string) => {
Refactor this function to reduce its Cognitive Complexity from 19 to the 15 allowed.

      try {
        const response = await axios.post(`${authURL}${path}`, {
          username,
          password,
        });
        
if (response.status >= 300 
|| response.status < 200) {
          
switch (response.status) {
            case 401:
              return 'Unauthorized';
            case 403:
              return 'Forbidden';
            case 404:
              return 'Not Found';
            case 500:
              return 'Internal Server Error';
            default:
              return 'Unknown Error';
          }
        }
        const data: unknown = response.data;
        
if (typeof data !== 'object' 
|| data === null) return 'Invalid response';
        
if (!('token' in data) 
|| !data.token) return 'Invalid token';
        const responseToken = data.token;
        
if (typeof responseToken !== 'string') return 'Invalid token type';
        setToken(responseToken);
        return null;
      } 
catch (error: unknown) {
        
if (error instanceof Error) {
          const message = error.message;
          
if (message.includes('401')) {
            return 'Unauthorized';
          } else 
if (message.includes('403')) {
            return 'Forbidden';
          } else 
if (message.includes('404')) {
            return 'Not Found';
          }
          return message;
        } else 
if (typeof error === 'string') {
          return error;
        } 
else {
          return 'Unknown error';
        }
      }
    },
    [setToken, authURL],
```

---
