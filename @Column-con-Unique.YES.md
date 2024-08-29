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


```java

 if (findByPkInternal(icono.getIdicono(),mongodbDatabaseValue,  mongodbCollectionValue).isPresent()) { 
                   MessagesUtil.warning("There is already a record with that id");
                    exception = new JmoordbException("There is already a record with that id");
                               }
               	else{
		  success= Boolean.TRUE;
	     }

```


* Genera valores del método save()


* Valores del método update()




