inQuam is developed in a (mostly) functional & test driven manner

The app consists in a series of React Functional Components that remain as self contained & independent as possible

Algebraic data types, together with type guards, are thoroughly used to implement most of the logic. Type definitions can be found at the Component.types.ts file

When possible, tests are written from the user perspective, disregarding implementation details, as recommended by React Testing Library guidelines. They can be found at Component.test.tsx

Thanks to a series of linters, together with prettier, we have tweaked TypeScript to ensure a nice functional syntax inspired by the likes of Elm or Kotlin. And yes, we are not using semicolons! Check our Style Guide
