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

* En el metodo save(), update()

```java
 
 if (findByPkInternal(icono.getIdicono(),mongodbDatabaseValue,  mongodbCollectionValue).isPresent()) { 
                   MessagesUtil.warning("There is already a record with that id");
                    exception = new JmoordbException("There is already a record with that id");
                               }
               	else{
// Genera un filtro por cada columna con los atributos UNIQUE.YES
Y VERIFICA SI NO HAY DOCUMENTOS CON ESAS CONDICIONES

                      Bson filter = Filter.eq(
                                     
                         );
                      if(count
                      
		  success= Boolean.TRUE;
	     }

```


* Genera valores del método save()


* Valores del método update()




