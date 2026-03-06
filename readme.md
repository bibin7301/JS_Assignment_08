# Assignment 08
# Array Methods()
________________________________________

## 1. Using map()
const numbers = [2, 4, 6, 8];
Create a new array where each number is squared.
Expected Output:
[4, 16, 36, 64]

```
const numbers = [2, 4, 6, 8];
numbers.map((item) => {
    console.log(item * item);
})

```
## 2. Using filter()
const words = ["apple", "banana", "kiwi", "mango", "grape"];
 Return words that have more than 5 letters.
```
 const words = ["apple", "banana", "kiwi", "mango", "grape"];
const longWords = words.filter(word => word.length > 5);
console.log(longWords);

```
## 3. Using reduce()
const numbers = [5, 10, 15];
 Find the product (multiplication) of all numbers.
Expected Output:
750
```
const numbers = [5, 10, 15];
const result = numbers.reduce((acc, amt) => {
    return acc * amt
})
console.log(result);
```
## 4. Using find()
const employees = [
  { id: 101, name: "Alice", salary: 4000 },
  { id: 102, name: "Bob", salary: 6000 },
  { id: 103, name: "Charlie", salary: 5000 }
];
 Find the employee whose salary is 6000.
```
const employees = [
    { id: 101, name: "Alice", salary: 4000 },
    { id: 102, name: "Bob", salary: 6000 },
    { id: 103, name: "Charlie", salary: 5000 }
];
const employee = employees.find(emp => emp.salary === 6000)
console.log(employee);


```
## 5. Using some()
const temperatures = [22, 25, 19, 30, 28];
 Check if any temperature is above 29.
```
const temperatures = [22, 25, 19, 30, 28];
console.log(temperatures.some((item) => item > 29));

// True


```
## 6. Using every()
const ages = [18, 21, 25, 30];
 Check if all people are adults (age >= 18).
```
const ages = [18, 21, 25, 30];
console.log(ages.every((item) => item >= 18));

//True
```
## 7. Using sort()
const names = ["Shon", "Alice", "Bob", "David"];
 Sort the names alphabetically.
```
const names = ["Shon", "Alice", "Bob", "David"];
names.sort()
console.log(names);

```
## 8. Using includes()
const roles = ["admin", "editor", "user"];
 Check if "moderator" exists in the array.
```
 const roles = ["admin", "editor", "user"];
console.log(roles.includes("moderator"));


```
## 9. Filter + Map
const students = [
  { name: "John", marks: 80 },
  { name: "Jane", marks: 45 },
  { name: "Jack", marks: 90 },
  { name: "Jill", marks: 35 }
];
 Get names of students who scored more than 50.
Expected Output:
["John", "Jack"]

```
const students = [
    { name: "John", marks: 80 },
    { name: "Jane", marks: 45 },
    { name: "Jack", marks: 90 },
    { name: "Jill", marks: 35 }
];
const pass = students.filter(student => student.marks > 50)
    .map(student => student.name)
console.log(pass);
```
## 10. Reduce (Real-World Example)
const cart = [
  { item: "Shirt", price: 500, quantity: 2 },
  { item: "Shoes", price: 2000, quantity: 1 },
  { item: "Hat", price: 300, quantity: 3 }
];
Calculate the total cost of the cart.

```
let cart = [
    { item: "Shirt", price: 500, quantity: 2 },
    { item: "Shoes", price: 2000, quantity: 1 },
    { item: "Hat", price: 300, quantity: 3 }
]
let totalCost = 0
let i = 0
let arr = [0]
while (i < cart.length) {
    let itemPrice = cart[i].price * cart[i].quantity
    arr[i + 1] = itemPrice
    i++
}
let totalPrice = arr.reduce((accumulator, amount) => {
    return accumulator + amount

}
)
console.log(totalPrice);


```
## 11. Find + Condition
const users = [
  { username: "john123", active: false },
  { username: "jane456", active: true },
  { username: "jack789", active: false }
];
Find the first active user.
```
const users = [
    { username: "john123", active: false },
    { username: "jane456", active: true },
    { username: "jack789", active: false }
];
const activeUser = users.find(user => user.active === true)
console.log(activeUser);


```
## 12. Challenge Problem (Advanced Thinking)
const numbers = [1, 2, 3, 4, 5, 6];
 Return a new array containing only even numbers multiplied by 3.
Expected Output:
[6, 12, 18]
```
const numbers = [1, 2, 3, 4, 5, 6];
const even = numbers.filter(item => item % 2 === 0)
    .map(item => item * 3)
console.log(even);## 
```
