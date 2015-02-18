Visualizar el diagrama de mapeo y realizar las siguientes consultas HQL con las tablas de MySQL


from Answer

from Answer as a where a.question.idAnswer = 1

select idAnswer, text from Answer as a where a.question.idQuestion = 1

from Question as q join q.answers

from Question as q left  outer join q.answers