# SCT_WD_1
RESPONSIVE LANDING PAGE 
const navbar = document.createElement("div");
navbar.style.position = "fixed";
navbar.style.top = "0";
navbar.style.width = "100%";
navbar.style.backgroundColor = "lightblue";
navbar.style.padding = "15px";
navbar.style.textAlign = "center";
navbar.style.transition = "0.3s";

const menuItems = ["Home", "About", "Services", "Contact"];

menuItems.forEach(item => {
    const link = document.createElement("a");
    link.textContent = item;
    link.href = "#";
    link.style.margin = "20px";
    link.style.textDecoration = "none";
    link.style.color = "black";
    link.style.fontSize = "18px";

    link.onmouseover = () => {
        link.style.color = "red";
    };

    link.onmouseout = () => {
        link.style.color = "black";
    };

    navbar.appendChild(link);
});

document.body.appendChild(navbar);

window.onscroll = function () {
    if (window.scrollY > 50) {
        navbar.style.backgroundColor = "black";
        navbar.style.color = "white";
    } else {
        navbar.style.backgroundColor = "lightblue";
    }
};
