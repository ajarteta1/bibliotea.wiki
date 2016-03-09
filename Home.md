Welcome to the bibliotea wiki!

package biblioteca;

public class libro {
    private String titulo;
    private String genero;
    private int año;
    private String palabras_claves;
    private String editorial;
    private String ubicacion;

    public libro(String titulo, String genero, int año, String palabras_claves, String editorial, String ubicacion) {
        this.titulo = titulo;
        this.genero = genero;
        this.año = año;
        this.palabras_claves = palabras_claves;
        this.editorial = editorial;
        this.ubicacion = ubicacion;
    }

    public String getTitulo() {
        return titulo;
    }
    public void setTitulo(String titulo) {
        this.titulo = titulo;
    }
    public String getGenero() {
        return genero;
    }
    public void setGenero(String genero) {
        this.genero = genero;
    }
    public int getAño() {
        return año;
    }
    public void setAño(int año) {
        this.año = año;
    }
    public String getPalabras_claves() {
        return palabras_claves;
    }
    public void setPalabras_claves(String palabras_claves) {
        this.palabras_claves = palabras_claves;
    }
    public String getEditorial() {
        return editorial;
    }
    public void setEditorial(String editorial) {
        this.editorial = editorial;
    }
    public String getUbicacion() {
        return ubicacion;
    }
    public void setUbicacion(String ubicacion) {
        this.ubicacion = ubicacion;
    }    
}
