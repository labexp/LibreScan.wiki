En el archivo oculto .projectConfig.yaml se pueden encontrar las siguientes etiquetas:


 1.**camera:** Esta etiqueta contiene la información del **iso** que es la cantidad de luz que necesita la cámara para hacer la fotografía. También esta **last-pic-number** el cual contiene el último número de la fotografía tomada. Y al final esta **zoom** que permite alejar o acercar la imagen.

2.**general-info:**  En esta etiqueta se puede encotrar  **description** que es la descripción del documento escaneado, también se puede encontrar **name** que es el nombre de este documento y por último esta **out-formats**  que es el formato del pdf utilizado. 

3.**scantailor:** Esta etiqueta contiene la información necesaria para realizar los archivos tiff. Algunas cosas de su contenido son **color-mode** que es el color que van a tener el documento una ver procesado, **despeckle** es si se desea eliminar algún punto de la imagen a procesar, **dewarping** es una opción que permite enderezar lineas de la fotografía una vez escaneada, **dpi-x y dpi-y** son los puntos por pulgada que define la resolución de las imágenes,  **margins-bottom, margins-left, margins-rigth y margins-top** son los márgenes que va a tener el documento después de ser procesado y por último **threshold** es un ajuste que establece la cantidad de frecuencia que se va a poner en el punto del proyecto. 

4.**tesseract:** Esta etiqueta contiene información del **input-extension** es el formato del archivo que ocupa de entrada esta biblioteca, **lang** es en el idioma que esta el documento a procesar y por último **output-format** es el formato que va a tener archivo después de ser procesado.
