# hw002

nav ul a:hover {
color: var(--IRIS);
}

nav ul a:is(:hover, .active) {
color: var(--IRIS);
}

nav li:first-child a {
color: var(--IRIS);
}

nav .list:not(:has(a:hover)) li:first-child a:not(:hover),
nav .list li a:hover {
color: var(--IRIS);
transition: 0.25s ease;
}

nav .list:not(:has(a:is(:hover, :focus))) li:first-child a,
nav .list li a:is(:hover, :focus) {
color: var(--IRIS);
transition: 0.25s ease;
}
