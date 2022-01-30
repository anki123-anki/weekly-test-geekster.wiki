Welcome to the weekly-test-geekster wiki!

           //A program to print the nth fibonacci number(taking input from user)
 number = parseInt(prompt('Enter the number of terms: '));
 n1 = 0;
 n2 = 1;
console.log('Fibonacci Series:');

for (let i = 1; i <= number; i++) {
    console.log(n1);
    nextTerm = n1 + n2;
    n1 = n2;
    n2 = nextTerm;
}

