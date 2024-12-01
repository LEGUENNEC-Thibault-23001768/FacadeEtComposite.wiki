public interface Marchandise {
    double getPrice();
}
public class Telephone implements Marchandise {
    private double price;

    public Telephone(double price) {
        this.price = price;
    }

    @Override
    public double getPrice() {
        return this.price;
    }
}

public class Ordinateur implements Marchandise {
    private double price;

    public Ordinateur(double price) {
        this.price = price;
    }

    @Override
    public double getPrice() {
        return this.price;
    }
}

import java.util.ArrayList;
import java.util.List;

public class Boite implements Marchandise {
    private List<Marchandise> contenu = new ArrayList<>();

    public void ajouter(Marchandise marchandise) {
        contenu.add(marchandise);
    }

    @Override
    public double getPrice() {
        return contenu.stream().mapToDouble(Marchandise::getPrice).sum();
    }
}
``