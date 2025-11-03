#!/usr/bin/env node

const readline = require('readline');

// In-memory data array
const students = [];

// Setup readline interface
const rl = readline.createInterface({
  input: process.stdin,
  output: process.stdout,
  prompt: 'CLI> '
});

// Helper functions
function listStudents() {
  if (students.length === 0) {
    console.log('No students in the list.');
  } else {
    console.log('Students:');
    students.forEach((s, idx) => {
      console.log(`${idx + 1}. Name: ${s.name}, Age: ${s.age}`);
    });
  }
}

function addStudent() {
  rl.question('Enter name: ', name => {
    rl.question('Enter age: ', ageStr => {
      const age = parseInt(ageStr, 10);
      if (!name || isNaN(age)) {
        console.log('Invalid input. Student not added.');
      } else {
        students.push({ name, age });
        console.log(`Student "${name}" added.`);
      }
      rl.prompt();
    });
  });
}

function updateStudent() {
  rl.question('Enter student number to update: ', numStr => {
    const num = parseInt(numStr, 10);
    if (isNaN(num) || num < 1 || num > students.length) {
      console.log('Invalid student number.');
      rl.prompt();
    } else {
      const idx = num - 1;
      const current = students[idx];
      console.log(`Current: Name = ${current.name}, Age = ${current.age}`);
      rl.question('Enter new name (leave blank to keep): ', name => {
        rl.question('Enter new age (leave blank to keep): ', ageStr => {
          if (name) current.name = name;
          if (ageStr) {
            const age = parseInt(ageStr, 10);
            if (!isNaN(age)) {
              current.age = age;
            } else {
              console.log('Invalid age input; age not changed.');
            }
          }
          console.log('Student updated.');
          rl.prompt();
        });
      });
    }
  });
}

function deleteStudent() {
  rl.question('Enter student number to delete: ', numStr => {
    const num = parseInt(numStr, 10);
    if (isNaN(num) || num < 1 || num > students.length) {
      console.log('Invalid student number.');
    } else {
      const removed = students.splice(num - 1, 1)[0];
      console.log(`Removed student: ${removed.name}`);
    }
    rl.prompt();
  });
}

function showHelp() {
  console.log(`
Available commands:
  list    → List all students
  add     → Add a new student
  update  → Update an existing student
  delete  → Delete a student
  help    → Show this help
  exit    → Exit the CLI
  `);
}

// CLI start
console.log('Welcome to Student Manager CLI');
showHelp();
rl.prompt();

rl.on('line', line => {
  const input = line.trim().toLowerCase();
  switch (input) {
    case 'list':
      listStudents();
      break;
    case 'add':
      addStudent();
      return;  // skip extra prompt now
    case 'update':
      updateStudent();
      return;
    case 'delete':
      deleteStudent();
      return;
    case 'help':
      showHelp();
      break;
    case 'exit':
      console.log('Goodbye!');
      rl.close();
      return;
    default:
      console.log(`Unknown command: "${input}"`);
      showHelp();
  }
  rl.prompt();
});

rl.on('close', () => {
  process.exit(0);
});
