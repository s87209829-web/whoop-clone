// 1:
function sum(a) {
    if (a > 0) {
        console.log("Musbat");
    } else if (a < 0) {
        console.log("Manfiy");
    } else {
        console.log("Nol");
    }
}

sum(-4);
console.log("---------*---------");

// 2:
function yosh(yosh) {
    if (yosh < 7) {
        console.log("Bog‘cha");
    } else if (yosh >= 7 && yosh <= 17) {
        console.log("Maktab o‘quvchisi");
    } else if (yosh >= 18 && yosh <= 60) {
        console.log("Katta yosh");
    } else {
        console.log("Nafaqaxo‘r");
    }
}

yosh(12);
yosh(25);
console.log("---------*---------");

// 3:
function yigindi(n) {
    let sum = 0; 
    for (let i = 1; i <= n; i++) {
        sum += i;
    }
    console.log(sum);
}

yigindi(5);
console.log("---------*---------");

// 4:
function juftSon(n) {
    for (let i = 0; i <= n; i++) {
        if (i % 2 === 0) {
            console.log(i);
        }
    }
}

juftSon(10);
console.log("---------*---------");

// 5:
function engKatta(a, b, c) {
    if (a === b && b === c) {
        console.log("Teng sonlar");
    } else {
        if(a > b && a > c) {
            console.log(a);
        } else if(b > a && b > c) {
            console.log(b);
        } else {
            console.log(c);
        }
    }
}

engKatta(35, 44, 68);
console.log("---------*---------");

// 6:
function kvadrat(num) {
    return num ** 2;
}
console.log(kvadrat(6));
console.log("---------*---------");
// 7:
function teskariSanoq(n) {
    while (n >= 0) {
        console.log(n);
        n--;
    }
}

teskariSanoq(8);
console.log("---------*---------");// 1:
function sum(a) {
    if (a > 0) {
        console.log("Musbat");
    } else if (a < 0) {
        console.log("Manfiy");
    } else {
        console.log("Nol");
    }
}

sum(-4);
console.log("---------*---------");

// 2:
function yosh(yosh) {
    if (yosh < 7) {
        console.log("Bog‘cha");
    } else if (yosh >= 7 && yosh <= 17) {
        console.log("Maktab o‘quvchisi");
    } else if (yosh >= 18 && yosh <= 60) {
        console.log("Katta yosh");
    } else {
        console.log("Nafaqaxo‘r");
    }
}

yosh(12);
yosh(25);
console.log("---------*---------");

// 3:
function yigindi(n) {
    let sum = 0; 
    for (let i = 1; i <= n; i++) {
        sum += i;
    }
    console.log(sum);
}

yigindi(5);
console.log("---------*---------");

// 4:
function juftSon(n) {
    for (let i = 0; i <= n; i++) {
        if (i % 2 === 0) {
            console.log(i);
        }
    }
}

juftSon(10);
console.log("---------*---------");

// 5:
function engKatta(a, b, c) {
    if (a === b && b === c) {
        console.log("Teng sonlar");
    } else {
        if(a > b && a > c) {
            console.log(a);
        } else if(b > a && b > c) {
            console.log(b);
        } else {
            console.log(c);
        }
    }
}

engKatta(35, 44, 68);
console.log("---------*---------");

// 6:
function kvadrat(num) {
    return num ** 2;
}
console.log(kvadrat(6));
console.log("---------*---------");
// 7:
function teskariSanoq(n) {
    while (n >= 0) {
        console.log(n);
        n--;
    }
}

teskariSanoq(8);
console.log("---------*---------");
