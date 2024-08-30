```java
@Entity

public class Persona{

@Unique(name="byname", fields={""})
@Column
private String name;

@Unique(name="bydeportegrupo", fields={"deporte","grupo.idgrupo"})
@Column
private String deporte;
@Referenced
Grupo grupo;


```

Genera los valores para los metodos save y update validando si existen.
