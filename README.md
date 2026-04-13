use std::io::{self, Write};

const N: usize = 100;

struct Cadena { // struct -> clase 
    longitud: usize, // hola -> 4
    caracteres: [char; N], //[] -> vector fijo
}

impl Cadena {

    fn new() -> Cadena {
        Cadena {
            longitud: 0,
            caracteres: ['\0'; N],
        }
    }

    fn caracter_mas_repe(&self) -> char {
        if (self.longitud == 0) {
            return ' '; // " " != ' ' -> " " (se usan para las cadenas) y ' ' (se usan solo para los caracters)
        }

        let mut max_rep = 0;
        let mut char = ' ';

        for i in 0..self.longitud {
            let caracter_actual = self.caracteres[i];
            let mut contador = 0;

            for j in 0..self.longitud {
                if caracter_actual == self.caracteres[j] {
                    contador += 1;
                }
            }

            if contador > max_rep {
                max_rep = contador;
                char = caracter_actual;
            }
        }
        char
    }

    fn convertirAMay(&mut self) { 
        for i in 0..self.longitud {
            self.caracteres[i] = self.caracteres[i].to_ascii_uppercase(); 
        }
    }

    fn invertir(&mut self) {
        let mitad = self.longitud / 2;

        for i in 0..mitad {
            let posiicon_op = self.longitud - 1 - i;
            
            let temp = self.caracteres[i];

            self.caracteres[i] = self.caracteres[posiicon_op];

            self.caracteres[posiicon_op] = temp;
        }
    }

    fn es_palindromo(&self) -> bool {

        if self.longitud <= 1 {
            return true;
        }

        let mitad = self.longitud / 2;

        for i in 0..mitad {
            let posiicon_op = self.longitud - 1 - i;
            
            if self.caracteres[i] != self.caracteres[posiicon_op] {
                return false;
            }
        }
        
        true
    }

    fn obt_longitud(&self) -> usize { // &self es solo lectura 
        self.longitud
    }

    fn add_char(&mut self, c: char) { // &mute self -> leer y escribir
        if self.longitud < N {
            self.caracteres[self.longitud] = c;
            self.longitud += 1;
        }
    }

    /*fn obt_char(&self, posicion: usize) -> char {
        
    }*/

    // limpia la cadena para poder ingresar una nueva
    fn limpiar(&mut self) {
        self.longitud = 0;
        self.caracteres = ['\0'; N];
    }

    // muestra la cadena completa carácter por carácter
    fn mostrar(&self) {
        for i in 0..self.longitud {
            print!("{}", self.caracteres[i]);
        }
        println!();
    }
}

// ── helpers de entrada ──────────────────────────────────────────────
fn leer_linea() -> String {
    let mut entrada = String::new();
    io::stdin().read_line(&mut entrada).expect("Error al leer");
    entrada.trim().to_string()
}

fn leer_numero() -> Option<usize> {
    leer_linea().parse::<usize>().ok()
}

// ── menú ────────────────────────────────────────────────────────────
fn mostrar_menu(c: &Cadena) {
    // construimos la cadena actual para mostrarla en el encabezado
    let mut preview = String::new();
    for i in 0..c.longitud {
        preview.push(c.caracteres[i]);
    }
    if preview.is_empty() {
        preview = String::from("(vacía)");
    }

    println!("\n╔══════════════════════════════════╗");
    println!("║   CADENA: {:>22}  ║", preview);
    println!("╠══════════════════════════════════╣");
    println!("║  1. Ingresar nueva cadena        ║");
    println!("║  2. Mostrar cadena               ║");
    println!("║  3. Longitud                     ║");
    //println!("║  4. Obtener carácter (posición)  ║");
    //println!("║  4. Mostrar Caracter mas Repetido║");
    println!("║  4. Mostrar caractar + repe      ║");
    println!("║  5. Convertir a mayus            ║");
    println!("║  6. invertir                     ║");
    println!("║  7. es Palindromo                ║");
    println!("╠══════════════════════════════════╣");
    println!("║  Q. Salir                        ║");
    println!("╚══════════════════════════════════╝");
    print!("   Opción: ");
    io::stdout().flush().expect("Error al mostrar menú");
}

fn main() {
    println!("════════════════════════════════════");
    println!("  Cadenas - POO — Programación I   ");
    println!("════════════════════════════════════");

    let mut c = Cadena::new(); //definiendo la instancia de tipo Cadena

    loop {
        mostrar_menu(&c);
        let opcion = leer_linea();

        match opcion.as_str() {
            "1" => {
                println!("  Ingresa la cadena:");
                let entrada = leer_linea();

                c.limpiar(); // reiniciamos antes de cargar la nueva

                // ── proceso artesanal: carácter por carácter ──
                for ch in entrada.chars() {
                    c.add_char(ch);
                }

                println!("  ✓ Cadena cargada ({} caracteres)", c.obt_longitud());
            }

            "2" => {
                print!("  Cadena: ");
                c.mostrar();
            }

            "3" => println!("  Longitud: → {}", c.obt_longitud()),

            /*"4" => {
                println!("  Ingresa la posición (1 = izquierda):");
                match leer_numero() {
                    Some(pos) if pos >= 1 && pos <= c.obt_longitud() => {
                        println!("  Carácter en posición {}: → '{}'", pos, c.obt_char(pos));
                    }
                    Some(_) => println!("  Posición fuera de rango (1 a {}).", c.obt_longitud()),
                    None    => println!("  Posición inválida."),
                }
            } */

           "4" => {
                let resultado = c.caracter_mas_repe();

                println!("el caracter mas repetido es: '{}'", resultado);
            }

            "5" => {
                println!("La cadena convertida a mayusculas es: ");
                c.convertirAMay();
            }

            "6" => {
                println!("La cadena invertida es: ");
                c.invertir();
            }

            "7" => {
                let resultado = c.es_palindromo();

                if resultado != true {
                    println!("La cadena ingresada no es palindrome")
                } else {    
                    println!("   ✓  la cadena ingresada es palindrome");
                }
            }

            "q" | "Q" => { println!("\n  Hasta luego.\n"); break; }
            _          => println!("  Opción no válida."),
        }
    }
}
