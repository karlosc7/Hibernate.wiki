Generar las clases de la base de datos QUIZIT de MySQL

visualizar después el código de las clases Question.java y Answer.java, y fíjate en los atributos generados, estos cambiarán según la base de datos utilizada

Answer

byte idAnswer

Question question

String text

Boolean isCorrect

 

Question

byte idQuestion;

String text;

String category;

Set<Answer> answers = new HashSet<Answer>(0);