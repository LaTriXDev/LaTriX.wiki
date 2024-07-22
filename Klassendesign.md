UML-Klassendesign:

![include](https://www.plantuml.com/plantuml/png/nLPHJoCt47xFh_0Zg9T8zqxHzH9AKKEBZa2HJgV8xCu5zxpsofubf3J_lVOwkzx4PXr89VAGnFPytypEp3VhJngfmghWWv9cF-W2o9JE5BkRiliPQDJaUK3C9-DKQs9t9XJfEGXG5ALof_NdsH0XozP4es9YyVKRGMCzTojTcwq77Qw9hEuvN59p_jJBgu3cKl3LcaoPnXDv_pTa-FNRAPdd1jBQNPo9gd3eZiqveDy_EWx3-9LBYkyUnIravkGT0_Y5iuKeGE0xnc1Tc-Q3kx4KZw0GkhuV9SjhYytXLll86dRaLYTvVNHAYdhvOTEG19vAo13okLiVlqZjMYB6_DsUl9tOLRdXTAissiTw-O5iPs2qmQnAs5ZCqVn_XMyNUblVU982jwqzeSs_7f--ac7xdFmx7FQBlGyObsSI5meg3Ob9mACIyseuF0txrm6ZZv361O-GXWIFa4Qj1-7StnhvBmeIZ9QzG_9CE7mtFPAP1PWsLcpnW6IzRUwRsTXdabU5C9PowUnYhn7YN6_ByMHsshJnp7Tmf6N9ptvtv28xJdboCNfFZKvdNg9xUJ9sSUqQKtymSbc8H9KzK6LdPaixDXj74TUD_jO3GGlGffnDBSzlBhPgUQNaGj6YKyIVY7FdniKbPIBwZfIg-DX13L-U5bcb50WVzC2xSZIEt-ruh_PeFfKqFtBl2w91v3Q5Pu-MJIqqWG3uXtsPiEocdCYb-2ANUdvBUGKcJs81RsSQrnLvEzbDcLE4MdsAvRSCbk4pcsX_0wiG7PxDfEJNg5Xv2QAwG2Z6TJlDnvnbFte2IHDDZKB_1vel9l13U3vNYDAakLozdYJlfDMDWFaOEE-hLRSIrlQLzDVi7yzyKA1dEKCc5aOsg4mg7kJIhFgYZGBwd4v2fx_3wag1rhj-clq-kjZiDVtQcGFNAurGZCQoAAKmH9So1pwwi15J9a2Hh3dH8Uel9dAZsf4LlnvrOuzaBmNVaZ0HkwFX0BYR1qc66JpXP_b4qFtMoVgpmhB2579Axu6JpBcf5_iX_7EbBBdzlalPjW8bs9Nyth29adN2dBu9xkxxbqA2CPWu1ECpyM0YDnCFft4pSM-UDaF1H4nHN541d9JsksNRn-tCLTN-9bsm32i5jfVBzk_75aN8veBWRWNsNhbpfmolcJ6hmNhm2KHU5Vm_)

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
