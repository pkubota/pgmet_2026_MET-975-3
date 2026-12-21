
Descrição

Programação aplicada à implementação de métodos numéricos: raízes, sistemas lineares, interpolação, regressão, integração numérica e expansão em séries. Cada método entra como etapa da construção, calibração e análise de um modelo matemático de meteorologia e oceanografia.

Posição frente à MET-576-4

A MET-576-4 cobre interpolação (aula 3), estabilidade numérica, discretização temporal, esquemas explícitos e implícitos, difusão, métodos espectral e lagrangiano, coordenadas verticais, Arakawa e águas rasas, volumes e elementos finitos, MONAN e parametrizações. A MET-975-3 entrega os fundamentos e as ferramentas que a 576-4 assume. Não ensina esquemas de EDPs, estabilidade de esquemas, discretização temporal nem parametrizações.

Resultados de aprendizagem

Ao final, o aluno será capaz de:

Formular um modelo a partir de leis de conservação, explicitando hipóteses, escalas e adimensionalização.
Implementar em Python (código versionado, testado e reprodutível) os métodos de raízes, sistemas lineares, interpolação, regressão, integração/diferenciação e séries.
Escolher o método adequado e justificar a escolha (custo, convergência, precisão).
Calibrar um modelo com dados e quantificar a incerteza.
Verificar (convergência, conservação, solução analítica) e validar (observações) o modelo.
Chegar à MET-576-4 sabendo de onde vêm as equações e dominando as ferramentas.
Objetivo geral

Dado um sistema qualquer (físico, ambiental, biológico, de engenharia), o aluno consegue construir, resolver, calibrar e validar um modelo matemático dele. O curso ensina um método de modelar que se transfere entre áreas, e não um conjunto de modelos prontos.

Como o curso ensina a modelar qualquer sistema

Ciclo de modelagem como lista de verificação reutilizável (o "canvas do modelo"), usado em todo projeto:
pergunta e uso do modelo; 2) variáveis, parâmetros e fronteira do sistema; 3) hipóteses e o que se despreza; 4) leis de conservação e relações constitutivas; 5) análise dimensional e de escala (adimensionalização, teorema Pi de Buckingham); 6) escolha do tipo de modelo (mecanicista, estatístico, híbrido; discreto ou contínuo; determinístico ou estocástico); 7) solução (analítica ou numérica) e escolha do método; 8) calibração, verificação, validação, sensibilidade e limites de validade.
Dois trilhos em cada semana: (a) o método numérico do bloco e (b) uma oficina de modelagem, em que o mesmo ciclo é aplicado a um sistema de outra área.
O projeto do aluno é o sistema que ele escolhe na semana 1 (de preferência de ciências da Terra, mas livre). O balanço de energia é o modelo de referência do professor, resolvido em aula do início ao fim para mostrar o ciclo completo.
Avaliação de transferência: na prova final o aluno recebe um sistema novo, que não foi visto no curso, e entrega o canvas do modelo, um protótipo em Python e a lista de verificações.
