Cada cadeira do curso vai possuir seu próprio diretório, nele estarão os seguintes conteúdos:

Arquivo | Finalidade
------- | -----------
**resumos/** | Esse diretório se destina a resumos sobre assuntos especifícos da disciplina. Devem ser bem divididos e fáceis de entender.
**implementacoes/** | Esse diretório, que existe apenas para disciplinas em que seja pertinente, se destina a implementações úteis para os aqueles que estejam cursando a disciplina. Devem ser fáceis de entender e bem documentadas.
**dificuldadesComuns.md** | Contém a descrição das dificuldades mais comuns da disciplina e relatos de alunos que já a cursaram.
**extras.md** | Caso necessário, outros tópicos devem ser inseridos nesse arquivo.
**leites/** | Diretório com os leites dos períodos passados, separados por período (em seções do README.md ou em pastas). Preferencialmente, contém apenas provas e listas de exercícios.
**linksUteis.md** | Contém links de qualquer tipo de material que possa ser útil para estudar os assuntos da disciplina.
**visaoGeralEDicas.md** | Esse arquivo contém três seções: *Ementa*, uma lista dos tópicos formalmente abordados na disciplina, *Visão Geral*, uma breve descrição da disciplina e de sua importância para a carreira do cientista da computação, e *Dicas*, uma lista de dicas úteis para aqueles que irão começar a cursar a disciplina.

Para facilitar a criação dessa estrutura, você pode utilizar um *script* que disponibilizamos. Para usá-lo, basta ter Python instalado em sua máquina. Dito isso, navegue até a pasta [scripts](scripts/) em seu terminal:

```sh
cd scripts
```
Dê permissão ao arquivo:
```
chmod +x create_folder_structure
```
E em seguida, execute o comando:

```sh
./create_folder_structure
```

Agora basta informar o nome da disciplina e a nova pasta será criada!