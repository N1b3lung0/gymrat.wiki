Welcome to the gymrat wiki!

> `public enum Routine {
>   PUSH("push - empuje"),
>   PULL("pull - jalar"),
>   LEG("leg - piernas - tren inferior"),
>   FULLBODY("fullbody - cuerpo completo"),
>   UPPERBODY("upperbody - tren superior"),
>   ARMS("arms - brazos"),
>   SHOULDERS("shoulders - hombros")
> }`

`public enum Muscle {`
	`CHEST("chest - pecho"),`
	`BACK("back - espalda"),`
	`SHOULDER("shoulder - hombro"),`
	`BICEPS("biceps - bíceps"),`
	`TRICEPS("triceps - tríceps"),`
	`CUADRICEPS("cuadriceps - cuádriceps"),`
	`HAMSTRINGS("hamstrings - isquiotibiales"),`
	`GLUTEAL("gluteal - gluteos"),`
	`CORE("core - abdominales"),`
	`LUMBAR("lumbar - lumbares"),`
	`CALFS("calfs - gemelos"),`
	`ABDUCTORS("abductors - abductores"),`
	`ADDUCTORS("adductors - aductores"),`
	`FOREARMS("forearms - antebrazos"),`
	`TRAPEZE("trapeze - trapecio")`
`}`

`public enum Level {`
	`BEGINNERS("beginners - principiante"),`
	`INTERMEDIATE("intermediate - intermedio"),`
	`ADVANCED("advanced - avanzado")`
`}`

`public class Image {`
	`String name;`
	`String description;`
	`String url;`
`}`

`public class Video {`
	`String name;`
	`String description;`
	`String url;`
`}`

`public class Exercise {`
	`UUID id;`
	`String name;`
	`String description;`
	`Image image;`
	`Video video;`
	`Level level;`
	`Set<Routine> routines;`
	`Muscle primaryMuscle;`
	`Set<Muscle> secondaryMuscles;`
	`@OneToMany`
	`Set<ExerciseSeries> exerciseSeries;`
`}`

`public enum RestTime {`
    `THIRTY_SECONDS("30"),`
    `ONE_MINUTE("60"),`
    `NINETY_SECONDS("90"),`
    `TWO_MINUTES("120"),`
    `THREE_MINUTES("180"),`
    `FOUR_MINUTES("240"),`
    `FIVE_MINUTES("300");`

    `private final String seconds;`

    `RestTime(String seconds) {`
        `this.seconds = seconds;`
    `}`
`}`

`public class Series {`
	`UUID id;`
	`Integer serialNumber;`
	`Integer repetitionsToDo;`
	`Integer repetitionsDone;`
	`Integer intensity;`
	`Float weight;`
	`ZonedDateTime startSeries;`
	`ZonedDateTime endSeries;`
	`RestTime restTime;`
	`@ManyToOne`
	`ExerciseSeries exerciseSeries;`
`}`

`public class ExerciseSeries {`
	`UUID id;`
	`@ManyToOne`
	`Workout workout;`
	`@ManyToOne`
	`Exercise exercise;`
	`@OneToMany`
	`Set<Series> series;`
`}`

`public class Workout{`
	`UUID id;`
	`@OneToMany`
	`Set<ExerciseSeries> exerciseSeries;`
	`ZonedDateTime startWorkout;`
	`ZonedDateTime endWorkout;`
`}`