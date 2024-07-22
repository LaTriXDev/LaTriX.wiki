UML-Klassendesign:

![include](https://www.plantuml.com/plantuml/png/pLRVRzis47xFNq5WBpPM6UYxQtIrqyoOimMDamKe2eEHhWvNYXH8AexNvN_VKQ95sTGefnxG-i4soVk--tG_Zdgh3LMcpFbPGTClT0raGPUAtItO_HAqqUJh6S5FogdMnExCgA4N841H8vKzTP-Vo7YCN8QbamdHHZ6n_lY964IiwfMkJ9_FMdmpMTvpkAHu_XJZJf1R0Ssau5jaNp1jnlB-BqZDnqyJiieGrjZ-JERdeinhZfRL1HY_FnY6OjvpISqFekKM3QNwxZ9-uMmjSX3ckokn0h0muMugnICe0qw1OtsKBAjitF5UOSaAEAXNuwmwcf2yMhvofKhWgK0jaBbY7KR8cq89k3_RarEeNTuTQxrg53zMorTaFmuZXzaMu2nM1l-_o7ijlybsTwW2nuqzeRj_SQykes4nZVz9alWmY05ZZHl3XKtM1uaqH8MApxCacOHrN06ZZn33XO_G2maVeG_rV1RU3NlNGgGn0RlQkoHV2OVFM2KfBW1BMR7rWo7Fv13XQneXgUHbBj1ORiYpjmpl6-8qxFNcU3dPrVFIbt97xP8tVdTK2nmUuyrfzTvSsovznnxb3UswMnbD_S6eZePNbhILfGzKsM7QK4znOz3XtZMapQsWEMXCy2wx5pVplUnUARbMDDzBQ-sm7Y2Nb8dsoFP8ybwg_7KBcFpt24bBfV3NRxpfjlNXyd9gFwZ1E_BIxDbg8MasgAyRea5aDjZdZzQVMci2mqFWx_OkOkbDCPCRyK5kzEgMyX8mcc8DtyuqhNBtxMGtHKODL4shM7RBO3C8R53jhs3RIeTdIodvjL6ik0HHpWtaqogIgobdwPU8a7wY1RRr_q3p0OMVmlEkD4PYc8ljoqcoLbZhWR6Q0kUnNBKpOMrVI7_D_lRC9mazpvXXOetDOXI6ua5kS1LJsmc8EPs5Jd-3xPK2hG_zxFOZT9sJsjLho_HwgmtaewdC2ocGx59cm4Tpgveo0OgaknEDyqAKd8VWFvd8i857TWxeKVinEWBP1z_hPY8EfyG9S3SQ-XYMy6JUoITYwjygRd-KfYXD7t91xu6xkrHNY-CG_hdwBBdzlkkpRNgLc7Rt7msRALa5h6vrOWxtcskYZp4OFiHqZyTJYTnuF9N6ZSVZUPe81SEnZ-AA2k2aiDyDsp5kbowh-7lOy7F13ACS9rxJpODXhmwMcbA1BVYY-VlQlsguDupgnJLyrMtUNCP9KXkU8IfymUs2lmMHbJd_5m00)

Das UML-Diagramm zeigt die Struktur und Beziehungen zwischen verschiedenen Klassen und Komponenten eines Projekts, das als "LaTrix" bezeichnet wird.

## LaTrixLib

### Alignment
Ein Enumerationstyp, der die Ausrichtungen `left`, `center`, und `right` definiert.

### VectorType
Ein Enumerationstyp, der die Vektortypen `column` und `row` definiert.

### LaTeXConverter
Die Klasse `LaTeXConverter` übernimmt dabei die eigentliche Matrix/Vektor-zu-String-Konversion und wird als eigene Klassenbibliothek zur Verfügung gestellt. Insbesondere ist diese von den für die GUI-Darstellung im MAUI-Framework benötigten Klassen separiert (d.h. die Businesslogik der GUI greift nur auf die `LaTeXConverter`-Methoden zu, aber nicht umgekehrt), sodass sie auch einfach für Projekte genutzt werden kann, in denen die spezifische LaTrix-GUI-Implementierung keine Rolle spielt.

Beide Konversionsmethoden von `LaTeXConverter` (`LaTeXConverter.ConvertMatrixToLaTeX` sowie `LaTeXConverter.ConvertVectorToLaTeX`) sind generisch und können daher mit allen Datentypen genutzt werden, aus denen sich `MathNet`-Matrizen erstellen lassen (dabei handelt es sich speziell um Doubles, Floats und verschiedene Typen von komplexen Zahltypen). Sie besitzen außerdem ein optionales Argument, dem ein Objekt der `Alignment`-Enumeration übergeben werden kann und das bestimmt, ob die Matrix-Elemente in LaTeX links-, rechtsbündig oder zentriert angezeigt werden sollen. Optionen sind `Alignment.left` (linksbündig), `Alignment.center` (zentriert) sowie `Alignment.right` (rechtsbündig). Standardeinstellung ist zentriert. Der `ConvertVectorToLaTeX`-Methode kann zusätzlich noch das optionale Argument eines `VectorType` übergeben werden, je nachdem, ob der Vektor als Spaltenvektor (Standard; `VectorType.column`) oder Zeilenvektor (`VectorType.row`) interpretiert werden soll.

#### Methoden:
- `ConvertMatrixToLaTeX<T>(Matrix<T> matrix, Alignment alignment = Alignment.center)`: Statische Methode, die eine Matrix in LaTeX konvertiert.
- `ConvertVectorToLaTeX<T>(Vector<T> vector, Alignment alignment = Alignment.center, VectorType vector_type = VectorType.column)`: Statische Methode, die einen Vektor in LaTeX konvertiert.
- `GetAlignmentChar(Alignment alignment)`: Statische Methode, die das Ausrichtungszeichen für die gegebene Ausrichtung zurückgibt.

## LaTrixLibTests

### TestDataGenerator

#### Statisches Attribut:
- `test_strings`: Eine Liste von Test-Strings.

#### Klassen:
- **DoubleMatrixTestDataGenerator**
- **FloatMatrixTestDataGenerator**
- **VectorTestDataGenerator**
- **AlignmentTestDataGenerator**

Diese Klassen erben von `TestDataGenerator` und implementieren die Methode `GetEnumerator()`.

### TestLaTeXConverter
Die Test-Klasse für `LaTeXConverter`, `TestLaTeXConverter`, wird zwar in eigenen Dateien verwaltet und ist für die Einbindung von `LaTeXConverterLib` nicht unbedingt nötig, ist aber für Entwicklungszwecke der Bibliothek trotzdem mit dieser verbunden (wer an `LaTeXConverter` entwickelt, muss dabei auch die Tests der Testklasse erfüllen).

#### Methoden:
- `TestConvertDoubleMatrixToLaTeX(Matrix<double> matrix, string expected_string)`: Testet die Konvertierung einer Double-Matrix in LaTeX.
- `TestConvertFloatMatrixToLaTeX(Matrix<float> matrix, string expected_string)`: Testet die Konvertierung einer Float-Matrix in LaTeX.
- `TestConvertVectorToLaTeX(Vector<double> vector, LaTeXConverter.VectorType vector_type, string expected_string)`: Testet die Konvertierung eines Vektors in LaTeX.
- `TestMatrixAlignment(Matrix<double> matrix, LaTeXConverter.Alignment alignment, string expected_string)`: Testet die Ausrichtung einer Matrix in LaTeX.

## LaTrixGUI

### Form1

#### Attribute:
- `components`: Ein Container für die Komponenten der Form.
- Verschiedene `System.Windows.Forms`-Komponenten wie `DataGridView`, `NumericUpDown`, `TextBox`, `Label`, `ToolStrip`, `Panel`, `PictureBox`.

#### Methoden:
- `Form1_Load(object sender, EventArgs e)`: Lädt die Form.
- `NumericUpDownRows_ValueChanged(object sender, EventArgs e)`: Wird aufgerufen, wenn sich der Wert von `NumericUpDownRows` ändert.
- `NumericUpDownColumns_ValueChanged(object sender, EventArgs e)`: Wird aufgerufen, wenn sich der Wert von `NumericUpDownColumns` ändert.
- `UpdateDataGridView()`: Aktualisiert die `DataGridView`.
- `ToolStripMenuItem`-Ereignismethoden wie `Click`, `Alignment`, und `Copy`.
- `DataGridViewMatrix_SizeChanged(object sender, EventArgs e)`: Wird aufgerufen, wenn sich die Größe der `DataGridView` ändert.
- `DataGridViewMatrix_CellValueChanged(object sender, DataGridViewCellEventArgs e)`: Wird aufgerufen, wenn sich der Zellwert in der `DataGridView` ändert.
- `DataGridViewMatrix_EditingControlShowing(object sender, DataGridViewEditingControlShowingEventArgs e)`: Wird aufgerufen, wenn ein Bearbeitungskontrollfeld angezeigt wird.
- `ConvertMatrixToLaTeX()`: Konvertiert die Matrix in LaTeX.
- `dataGridViewMatrix_KeyPress(object sender, KeyPressEventArgs e)`: Wird aufgerufen, wenn eine Taste in der `DataGridView` gedrückt wird.
- `InitializeComponent()`: Initialisiert die Komponenten der Form.

### Program

#### Methode:
- `Main()`: Der Einstiegspunkt des Programms.

Dieses Diagramm zeigt die Beziehungen und Interaktionen zwischen verschiedenen Klassen und Komponenten, einschließlich Testdaten-Generatoren, LaTeX-Konvertierung und GUI-Elementen.
