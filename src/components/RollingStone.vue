<template>
	<svg viewBox="-6 -6 84 84" width="84" height="84" aria-hidden="true" xmlns="http://www.w3.org/2000/svg">
		<line x1="1.5" y1="74" x2="74" y2="1.5" stroke="currentColor" stroke-width="2" stroke-linecap="round" />
		<rect class="svg-rolling-stone" x="0" y="62" width="16" height="16" rx="2.4" fill="var(--pink)" />
	</svg>
</template>

<style>
/* https://codepen.io/pawelqcm/pen/dMqrqd */
.svg-rolling-stone {
	transform-box: fill-box;
	transform-origin: center;
	transform: translate(0, -16px) rotate(-45deg);
	animation: sisyphos 2.5s cubic-bezier(0.79, 0, 0.47, 0.97) infinite;
}

@keyframes sisyphos {
	0% {
		transform: translate(0, -16px) rotate(-45deg);
	}
	5% {
		transform: translate(0, -16px) rotate(-50deg);
	}
	20% {
		transform: translate(16px, -32px) rotate(47deg);
	}
	25% {
		transform: translate(16px, -32px) rotate(45deg);
	}
	30% {
		transform: translate(16px, -32px) rotate(40deg);
	}
	45% {
		transform: translate(32px, -48px) rotate(137deg);
	}
	50% {
		transform: translate(32px, -48px) rotate(135deg);
	}
	55% {
		transform: translate(32px, -48px) rotate(130deg);
	}
	70% {
		transform: translate(48px, -64px) rotate(217deg);
	}
	75% {
		transform: translate(48px, -64px) rotate(220deg);
	}
	100% {
		transform: translate(0, -16px) rotate(-225deg);
	}
}
</style>
