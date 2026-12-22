# Generador de dientes 3D para odontología

Genera **dientes permanentes didácticos** con las medidas medias publicadas, o usa **dientes y mandíbula escaneados**, y descarga el **STL** o un **3MF** con esmalte, dentina y pulpa en colores distintos. Funciona en el navegador, sin instalar nada y sin cuenta.

![Generador de dientes 3D de EXPERTOS3D](portada.jpg)

👉 **Úsalo online:** https://expertos3d.com/aplicaciones/odontologia-3d (con guía y preguntas frecuentes)

## Qué hace

**Diente por medidas** (modelo esquemático generado por código):

- 10 dientes permanentes: superiores (incisivos central y lateral, premolares 1.º y 2.º, molares 1.º y 2.º) e inferiores (incisivos central y lateral, premolares 1.º y 2.º).
- Lado derecho o izquierdo, con numeración FDI y Universal.
- Escala de ×1 a ×10.
- Diente entero o cortado en sentido vestíbulo-lingual o mesio-distal: dos mitades con el corte sobre la cama y la pulpa hundida 1 mm.
- Base con el nombre.
- 3MF con esmalte, dentina y pulpa como objetos separados.

**Diente escaneado:** los 16 dientes inferiores (31–38 y 41–48) de un escaneado publicado, con escala y base.

**Mandíbula escaneada:** la mandíbula sin peana, con opción de añadir los 16 dientes en dos filas delante para imprimirlos aparte (escala ×1, ×1,25 o ×1,5). Los dientes no se colocan solos en los alvéolos: se imprimen por separado y se insertan a mano, como en el simulador original.

## Limitaciones

- **Herramienta educativa.** No sirve para diagnóstico ni para fabricar restauraciones.
- La forma de cúspides, surcos y pulpa del diente por medidas es simplificada y no incluye cemento.
- Sin medidas abiertas no hay caninos, molares inferiores, terceros molares ni dientes temporales en el modo por medidas.
- La mandíbula a ×1,25 o más no cabe en una cama de 220 × 220 mm; el generador avisa.
- Los modelos no se han probado impresos de forma sistemática: revisa cada archivo en tu laminador.

## Usarlo en tu ordenador

Descarga `index.html` y `archivos.js` en la misma carpeta y abre `index.html` en el navegador. Necesita conexión: carga three.js, Manifold, opentype.js y la fuente Inter desde jsDelivr, y los escaneados desde [odontologia-3d-modelos](https://github.com/Expertos3D/odontologia-3d-modelos). Tus archivos se generan en el navegador y no se envían a ningún servidor.

Para usar otros escaneados, define `window.MODELOS_OD` con la URL de la carpeta antes de cargar la página.

## Fuentes y licencias

- **Código** (este repositorio): licencia MIT, ver [LICENSE](LICENSE).
- **Medidas de los dientes:** medias publicadas en capítulos de IntechOpen (CC BY 3.0): Grawish et al., «Permanent Maxillary and Mandibular Incisors», y Çekiç Nagaş et al., «The Permanent Maxillary and Mandibular Premolar Teeth» (*Dental Anatomy*, 2018); «External and Internal Root Canal Anatomy of the First and Second Permanent Maxillary Molars» (*Human Teeth*, 2020); grosor del esmalte: «Dental Anatomy and Morphology of Permanent Teeth».
- **Dientes y mandíbula escaneados:** Kızılay Ö. C., Pektaş M. Y., «3D-printable mandibular and individual tooth models for a reusable, low-cost tooth extraction simulator», Zenodo, 2026, https://doi.org/10.5281/zenodo.25185011, licencia [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Los cambios de EXPERTOS3D están descritos en [odontologia-3d-modelos](https://github.com/Expertos3D/odontologia-3d-modelos).
- Bibliotecas, no incluidas en el repositorio: [three.js](https://github.com/mrdoob/three.js) 0.187.0 (MIT), [Manifold](https://github.com/elalish/manifold) 4.0.0 (Apache 2.0), [opentype.js](https://github.com/opentypejs/opentype.js) 1.3.4 (MIT) y la fuente [Inter](https://github.com/rsms/inter) (SIL OFL 1.1).

Hecho por [EXPERTOS3D](https://expertos3d.com), guías de impresión 3D en español.

---

**EN:** Browser-based generator of 3D-printable teeth for dental education: 10 schematic permanent teeth built from published mean dimensions (IntechOpen, CC BY 3.0), with sagittal cuts and separate enamel, dentine and pulp in the 3MF, plus 16 scanned lower teeth and a scanned mandible (Zenodo 10.5281/zenodo.25185011, CC BY 4.0). Spanish interface, no account, nothing leaves your browser. Educational use only, not for diagnosis or restorations. Online: https://expertos3d.com/aplicaciones/odontologia-3d
