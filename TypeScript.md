# Instalación TypeScript
Abrimos una consola de comandos.
Debemos tener el paquete nodeJS (npm) instalado para poder instalar nuestros paquetes de JS externos.
Cuando tengamos NodeJS instalado ejecutaremos el siguiente comando:
**npm -g install typescipt**

# Tipado de variables
En typeScript es necesario especificar el tipo de las propiedades, de esta forma si a una funcín le queremos pasar un argumento de tipo texto, lo haríamos de la siguiente manera:
function Greeter(greeting: string) {
this.greeting = greeting;
}

# Creación de variables
Para crear una variable utilizaremos el comando “let”, al cual, una vez le asignemos un valor de un tipo de dato, no se le podrá asignar un valor de tipo diferente, a diferencia de javascript, que las variables son dinámicas y puedes reasignar el tipo de una variable.

//string
let myString = ‘Test’;
myString = 99;  //esta línea provocaría un error al compilar

//number
let myNumber = 50;
myNumber = ‘Test’; //esta línea provocaría un error al compilar

//boolean
let myBoolean = false;
myBoolean = 1; //esta línea también provocaría un error al compilar

Si no asignamos un valor en la inicialización de la variable, podremos asignar diferentes tipos a esta variable, pero siempre cogerá el último tipo asignado:
//assign types
let myTypeNumber;
myTypeNumber = 50;
myTypeNumber = ‘Test’; //esta línea NO provocaría un error al compilar

Para asignar un tipo de dato a una variable, se lo especificamos añadiendo “: {tipo_dato}” justo después del nombre de nuestra variable:
//assign types
let myTypeNumber: number;
myTypeNumber = 50;
myTypeNumber = ‘Test’; //esta línea SÍ provocaría un error al compilar

Para la asignación de valores en un array, funcionaría de la misma manera, pero también podemos asignar un valor “any” al array, de forma que pueda añadir datos de cualquier tipo.
//array
let myArray: any[] = [“Test1”, “Test”2];
myArray = [50]; //esta línea NO provocaría un error

Para crear una tuple y sabemos que valores tendrá cada posición se lo podemos asignar de la siguiente forma:
//tuples
let mytuple: [string, number] = [“Test1”, 50];

Para los enumeradores vamos a ver cómo se le asignan los valores por defecto y como modificarlos. Por defecto, si tenemos una lista de valores de un enum y no le asignamos valores, estos tendrán un valor de 0 a X. Para modificar el valor de uno de ellos simplemente le asignamos el número que queramos a ese valor del enum, pero teniendo en cuenta que el siguiente valor del enum seguiré el orden de la asignación anterior.
//enum
enum Color {
	Gray, //valor 0
	Green = 100, //valor 100
	Blue, //valor 101
	Yellow = 2 //valor 2
}

Para declarar un objeto es importante definir sus propiedades y el tipo de estas propiedades.
//objects
let userData: { name: string, age: number} = {
	Name: “Max”,
	Age: 27
};

Las propiedades de un objeto no tienen por qué ser tipos primarios, también podemos asignarle una función como una de sus propiedades.

//complex object
Let complex: {data: number[], output: (all: boolean) => number[]} = {
	data: [100, 3.99, 10],
	output: function (all: boolean): number[] {
		return this.data;
	}
};

Algo que nos permite Typescript es definir un alias para un tipo que queramos definir.

//type alias
Type Complex = {data: number[], output: (all: boolean) => number[]};
//complex object
Let complex: Complex = {
	data: [100, 3.99, 10],
	output: function (all: boolean): number[] {
		return this.data;
	}
};

También es posible definir múltiples tipos a una variable.

//union types
let multipleType: number | string = 27;
multipleType = “27”;

Podemos comprobar el tipo de una variable utilizando typeof

//Check types
let finalValue = 30;
if (typeof finalValue == “number”) {
	console.log(“Es un número”);
}

Existe el tipo “never” el cual significa que tu función no devolverá absolutamente nada, ni pintará nada por consola.

//never
function neverReturns(): never {
	Throw new Error(‘Un error!”);
}

Para declarar variables que admitan valores “null” se puede definir de la misma forma que la asignación de multiple tipos o asignarle un type “any”, pero este último no es muy recomendable, ya que pierde sentido el tipado de variables.

//Nullable Types
tet canBeNull: number | null = 12;
canBeNull = null;

# Opciones de compilación (tsconfig.json)
Ref: [ https://www.typescriptlang.org/docs/handbook/compiler-options.html]( https://www.typescriptlang.org/docs/handbook/compiler-options.html)
* compilerOptions
  * module: Especifica la generación de código del módulo: "None", "CommonJS", "AMD", "System", "UMD", "ES6", "ES2015" or "ESNext".
  * target: Especifica la versión de destino de ECMAScript.
  * noImplicitAny: Genera error en expresiones y declaraciones si se asigna el tipo “any”.
  * sourceMap: Genera el archivo .map con el cual podremos debuggear directamente en la consola del navegador en nuestro archivo “.ts”.
  * noEmitOnError: No emite salidas si se informa de algún error.
  * strictNullChecks: Verifica los valores null y undefined los cuales solo se pueden asignar a sí mismos o al tipo “any”.
  * noUnusedParameters: Genera un error si una función tiene parámetros que no utiliza.

# Funciones
A la hora de crear una función, es conveniente especificar el tipo de dato que va a retornar, o “void” en caso de que no devuelva nada.
//return string
function returnString(): string {
	Return “test”;
}
//void
function sayHallo(): void {
	console.log(“test”);
}
//tipado de argumentos
function calcula(value1: number, value2: number): number {
	Return value1 * value2;
}
//asignar a una variable el tipo de una función indicando su return
let calcula: (val1:number, val2: number) => number;

# Conocimientos
La extensión de los ficheros de Typescript es “.ts”, pero como el navegador no sabe interpretar typescript, cuando se importe un archivo “.ts” en nuestro código HTML lo llamaremos como si fuese Javascript:
<script src=”./script.js”></script>

Instrucciones
* npm init
* npm install lite-server --save-dev
* npm start
* tsc --init
* tsc



