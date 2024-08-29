# @Column


* Cuando se establece Unique.YES con la anotacion @Column

```java

@Entity()
@Column( unique=true)
public class Persona{

@Id
private Long idpersona;

@Column(unique =Unique.YES)
private String name;

```


* Genera valores del método save()


* Valores del método update()




