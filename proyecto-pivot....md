# **MANUAL DE ARQUITECTURA Y ESPECIFICACIÓN TÉCNICA DE IMPLEMENTACIÓN**

## **Sistema de Memoria Epistemológica Jerárquica y Bi-temporal (MEJB)**

**Documento Consolidado de Ingeniería y Despliegue sobre la Infraestructura Synapse**

## **1\. Filosofía del Proyecto y Lentes Epistemológicos**

Las arquitecturas convencionales de Generación Aumentada por Recuperación (RAG) sufren de dos limitaciones físicas fundamentales: la saturación de la ventana de contexto y la incapacidad de gestionar la obsolescencia de la información. Cuando se introducen de forma masiva múltiples libros, artículos científicos (*papers*), noticias y notas personales, los sistemas tradicionales aíslan los textos en fragmentos vectoriales planos (*chunks*). Como resultado, fragmentos contradictorios compiten entre sí durante la recuperación, provocando que el modelo de lenguaje (LLM) alucine o mezcle datos obsoletos con descubrimientos recientes.  
El Sistema de Memoria Epistemológica Jerárquica y Bi-temporal (MEJB) resuelve este problema redefiniendo la naturaleza del grafo de conocimiento mediante dos lentes dinámicos que guían el juicio crítico del LLM:

\[ Paradigma Synapse Original \] ──\> Lente Psicoterapéutico ──\> Evalúa la Psique del Usuario  
\[ Paradigma MEJB Modificado \]  ──\> Lente Epistemológico   ──\> Evalúa la Coherencia del Conocimiento

### **I. El Lente de Congruencia (Auditoría de Calidad y Verdad)**

Este lente evalúa el rigor y la fricción lógica entre los datos ingresados y el conocimiento estructurado preexistente. El LLM deja de buscar distorsiones cognitivas o estructuras de la personalidad para enfocarse en dos variables:

* **Disonancia de Fuentes:** No toda la información posee el mismo peso evidenciario. El sistema clasifica el origen de los datos de forma estricta (provenance\_type), permitiendo que un documento de alta jerarquía académica invalide o degrade afirmaciones basadas en medios informales.  
* **Consistencia Lógica:** Si una nueva entrada choca directamente con un hecho activo en el grafo, el sistema calcula la incongruencia y delega la resolución al bloque de *Insights* en lugar de generar duplicados confusos.

### **II. El Lente Evolutivo (Trayectoria del Conocimiento y del Criterio)**

Este lente gestiona la bi-temporalidad y el histórico de maduración del conocimiento en dos dimensiones continuas:

* **Evolución Externa (Línea de Tiempo del Mundo Real):** Mapea los cambios cronológicos de las afirmaciones científicas o históricas. El sistema actualiza las fronteras temporales (valid\_to) de manera automatizada en SurrealDB, permitiendo que el pasado coexista con el presente sin contaminar las consultas de actualidad.  
* **Evolución Interna (Línea de Tiempo del Usuario):** Registra cómo mutan las conclusiones y opiniones personales del usuario a medida que expone su grafo a mejores fuentes de información, rastreando la trazabilidad de su propio aprendizaje.

## **2\. Los Pilares Fundamentales de la Arquitectura**

El sistema se sostiene sobre tres pilares de ingeniería de datos:

### **Pilar 1: Estructura Jerárquica de Contexto (Abuelo \- Padre \- Hijo)**

Para mitigar el consumo excesivo de tokens y garantizar la máxima precisión, el conocimiento se organiza en un árbol ontológico con tres niveles de abstracción decreciente:

* **El Abuelo (Tema / Ontología Global):** Representa la raíz temática abstracta (ej. *Computación Cuántica*, *Geopolítica*). Alberga el índice general y el resumen consolidado de toda el área de estudio. Se almacena en la tabla theme de la base de datos.  
* **El Padre (Hechos / Capítulos / Eventos):** Son afirmaciones concretas o divisiones lógicas vinculadas al tema raíz (ej. *"El material LK-99 muestra propiedades de superconductividad"*). Alberga los metadatos de vigencia temporal y calidad de la fuente. Se almacena en la tabla pattern.  
* **El Hijo (Pasajes Atómicos):** Es la capa de almacenamiento de texto crudo e inalterable. Contiene los fragmentos indexados vectorialmente (párrafos, artículos, notas del usuario) para búsquedas por similitud semántica profunda. Se almacena en la tabla reflection.

### **Pilar 2: Bi-Temporalidad Determinista**

Cada hecho registrado en la capa de los Padres (pattern) cuenta con dos marcas temporales estrictas que resuelven los conflictos informativos directamente en la base de datos:

1. **Valid Time (Tiempo Válido):** Ventana temporal en la que el hecho es verídico en el mundo real (campos valid\_from y valid\_to). Un campo valid\_to \= NONE denota una verdad vigente en la actualidad.  
2. **System Time (Tiempo del Sistema):** Marca de tiempo inmutable gestionada por SurrealDB (first\_seen, last\_seen) que registra cuándo se enteró el sistema del documento.

### **Pilar 3: Rigor de Procedencia (provenance\_type)**

El sistema obliga al LLM a clasificar el tipo de fuente ingresada bajo un enumerado estricto para determinar su peso en el grafo:

* paper: Literatura científica y artículos revisados por pares (máxima prioridad de validez).  
* book: Libros de texto, monografías e información estructural de larga data.  
* news: Artículos periodísticos y reportes de actualidad.  
* chisme: Discusiones informales, hilos en redes sociales o datos no verificados.  
* conclusion\_personal: Anotaciones, reflexiones e interpretaciones directas del usuario respecto a un tema o hecho.

## **3\. Flujo y Acoplamiento de Ingeniería sobre Synapse**

El proyecto se acopla directamente sobre la arquitectura de LangGraph de Synapse sin alterar el esqueleto de sus nodos, el motor de streaming por Server-Sent Events (SSE) en service.py, ni la lógica de autenticación y sesiones de usuario.

      \[ Fragmento de Texto / Documento (Hijo) \]  
                         │  
                         ▼  
             ┌───────────────────────┐  
             │    1\. REFLECT (Node)  │  \<-- store\_reflection (Inserción de Texto Crudo)  
             └───────────┬───────────┘  
                         ▼  
             ┌───────────────────────┐  
             │ 2\. EXTRACT AGENT (RAG)│  \<-- extract\_patterns (Juicio de Tiempo y Fuente)  
             └───────────┬───────────┘  
                         ▼  
             ┌───────────────────────┐  
             │ 3\. UPDATE GRAPH (SDB) │  \<-- update\_graph (Versionado Temporal Automático)  
             └───────────┬───────────┘  
                         ▼  
             ┌───────────────────────┐  
             │ 4\. INSIGHT GENERATION │  \<-- generate\_insights (Auditoría Epistemológica)  
             └───────────────────────┘

La mutación operativa de los bloques de Synapse se divide en dos fases:

### **Bloque 1: reflect (La Ingestión y Extracción Jerárquica)**

* **store\_reflection:** Recibe el fragmento de texto original (Hijo), lo almacena en la tabla reflection e indexa su embedding vectorial en la tabla de documentos de SurrealDB.  
* **extract\_patterns:** El Agente de Extracción ejecuta herramientas para inspeccionar el grafo existente. Utiliza el nuevo prompt epistemológico para juzgar el fragmento, extrayendo el árbol jerárquico (Abuelo/Padre/Hijo), la procedencia y las fronteras de tiempo.  
* **update\_graph:** Recibe el JSON estructurado. Si el LLM dictamina que el nuevo hecho es más reciente y contradice un hecho del pasado, la base de datos actualiza el campo valid\_to del registro antiguo, desactivándolo para consultas del presente de forma determinista.

### **Bloque 2: insights (La Capa de Control y Consistencia)**

* **generate\_insights:** En lugar de generar interpretaciones psicoterapéuticas, este nodo se convierte en el **Auditor Epistemológico**. El LLM evalúa las discrepancias de calidad entre las fuentes históricas y el dato actual, emitiendo alertas automatizadas sobre la fiabilidad de la información y la evolución del criterio del propio usuario.

## **4\. Especificación Técnica de Código y Base de Datos**

A continuación, se detalla la implementación completa y sin resumir de los cuatro módulos del backend modificados para transformar el sistema.

### **A. Definición de Esquema Epistemológico Bi-temporal (reflect/db.py)**

Se reconfigura el archivo de definición de tablas de SurrealDB v3. Se inyectan las restricciones de tipo (SCHEMAFULL) y los campos de bi-temporalidad y procedencia a la tabla pattern, manteniendo la compatibilidad de nombres de variables requerida por el backend de Synapse.

Python  
import os  
from dotenv import load\_dotenv  
from surrealdb import Surreal  
from langchain\_openai import OpenAIEmbeddings  
from langchain\_surrealdb.vectorstores import SurrealDBVectorStore  
import langchain\_surrealdb.vectorstores as vs  
from langsmith import traceable

load\_dotenv()

EMBEDDING\_DIM \= 1536

\# \--- Patches de compatibilidad SurrealDB v3 \---  
vs.DEFINE\_INDEX \= """  
    DEFINE INDEX IF NOT EXISTS {index\_name}  
        ON TABLE {table}  
        FIELDS vector  
        HNSW DIMENSION {embedding\_dimension} DIST COSINE TYPE F32;  
"""

vs.SEARCH\_QUERY \= """  
    SELECT  
        id,  
        text,  
        metadata,  
        vector,  
        vector::distance::knn() AS similarity  
    FROM type::table($table)  
    WHERE vector \<|{k},COSINE|\> $vector  
        {custom\_filter\_str}  
    ORDER BY similarity  
"""

def \_get\_required\_env(\*names: str, default: str | None \= None) \-\> str:  
    for name in names:  
        value \= os.getenv(name)  
        if value and value.strip():  
            return value.strip()  
    if default is not None:  
        return default  
    if len(names) \== 1:  
        raise RuntimeError(f"Missing required environment variable: {names\[0\]}")  
    aliases \= ", ".join(names)  
    raise RuntimeError(f"Missing required environment variable (any of: {aliases})")

def get\_connection() \-\> Surreal:  
    surreal\_url \= \_get\_required\_env("SURREAL\_URL")  
    surreal\_ns \= \_get\_required\_env("SURREAL\_NS", "SURREAL\_NAMESPACE", default="main")  
    surreal\_db \= \_get\_required\_env("SURREAL\_DB", "SURREAL\_DATABASE", default="main")  
    surreal\_user \= \_get\_required\_env("SURREAL\_USER")  
    surreal\_pass \= \_get\_required\_env("SURREAL\_PASS")

    conn \= Surreal(url=surreal\_url)  
    conn.use(surreal\_ns, surreal\_db)  
    conn.signin({"username": surreal\_user, "password": surreal\_pass})  
    return conn

def get\_embeddings() \-\> OpenAIEmbeddings:  
    return OpenAIEmbeddings(model="text-embedding-3-small")

def get\_vector\_store(conn: Surreal, embeddings: OpenAIEmbeddings) \-\> SurrealDBVectorStore:  
    return SurrealDBVectorStore(embeddings, conn, embedding\_dimension=EMBEDDING\_DIM)

SCHEMA\_STATEMENTS \= \[  
    \# 1\. Capa del HIJO (Pasajes Atómicos \- Contenedor de Texto Crudo de Fuentes)  
    """DEFINE TABLE reflection SCHEMAFULL""",  
    """DEFINE FIELD text ON reflection TYPE string""",  
    """DEFINE FIELD created\_at ON reflection TYPE datetime DEFAULT time::now()""", \# System Time (Transaction)  
    """DEFINE FIELD daily\_prompt ON reflection TYPE option\<string\>""",  
    """DEFINE FIELD source ON reflection TYPE option\<string\>""",  
    """DEFINE FIELD user\_id ON reflection TYPE option\<string\>""",

    \# 2\. Capa del PADRE (Hechos, Capítulos y Afirmaciones Bi-temporales)  
    """DEFINE TABLE pattern SCHEMAFULL""",  
    """DEFINE FIELD name ON pattern TYPE string""",  
    """DEFINE FIELD category ON pattern TYPE string""",               \# Ej: "chapter", "factual\_claim"  
    """DEFINE FIELD description ON pattern TYPE string""",  
    """DEFINE FIELD occurrences ON pattern TYPE int DEFAULT 1""",  
    """DEFINE FIELD first\_seen ON pattern TYPE datetime DEFAULT time::now()""",  
    """DEFINE FIELD last\_seen ON pattern TYPE datetime DEFAULT time::now()""",  
    """DEFINE FIELD user\_id ON pattern TYPE option\<string\>""",  
    f"""DEFINE FIELD embedding ON pattern TYPE option\<array\<float\>\> ASSERT array::len($value) \= {EMBEDDING\_DIM} OR $value \= NONE""",  
    \# Campos Inyectados para el Lente Epistemológico y Bi-temporalidad  
    """DEFINE FIELD provenance\_type ON pattern TYPE string""",       \# "paper", "book", "news", "chisme", "conclusion\_personal"  
    """DEFINE FIELD valid\_from ON pattern TYPE datetime DEFAULT time::now()""", \# Valid Time Inicio  
    """DEFINE FIELD valid\_to ON pattern TYPE option\<datetime\>""",              \# Valid Time Fin (None \= Vigente)

    \# 3\. Capa del ABUELO (Raíz de la Ontología y Temáticas Globales)  
    """DEFINE TABLE theme SCHEMAFULL""",  
    """DEFINE FIELD name ON theme TYPE string""",                      \# Identificador único del Tema General  
    """DEFINE FIELD description ON theme TYPE string""",               \# Índice maestro o resumen de área  
    """DEFINE FIELD user\_id ON theme TYPE option\<string\>""",  
    f"""DEFINE FIELD embedding ON theme TYPE option\<array\<float\>\> ASSERT array::len($value) \= {EMBEDDING\_DIM} OR $value \= NONE""",

    \# Tablas de Relaciones de Grafo (Aristas/Edges)  
    """DEFINE TABLE reveals TYPE RELATION IN reflection OUT pattern""",     \# Hijo \-\> Revela \-\> Padre  
    """DEFINE FIELD strength ON reveals TYPE float DEFAULT 1.0""",  
    """DEFINE TABLE about TYPE RELATION IN reflection OUT theme""",         \# Hijo \-\> Pertenece a \-\> Abuelo  
    """DEFINE TABLE co\_occurs\_with TYPE RELATION IN pattern OUT pattern""", \# Conexiones horizontales entre hechos  
    """DEFINE FIELD count ON co\_occurs\_with TYPE int DEFAULT 1""",

    \# Tablas de soporte de usuarios de la infraestructura base de Synapse  
    """DEFINE TABLE app\_user SCHEMAFULL""",  
    """DEFINE FIELD email ON app\_user TYPE string""",  
    """DEFINE FIELD password\_hash ON app\_user TYPE string""",  
    """DEFINE FIELD telegram\_id ON app\_user TYPE option\<int\>""",  
    """DEFINE FIELD created\_at ON app\_user TYPE datetime DEFAULT time::now()""",  
    """DEFINE INDEX IF NOT EXISTS app\_user\_email\_idx ON app\_user FIELDS email UNIQUE""",  
    """DEFINE INDEX IF NOT EXISTS app\_user\_telegram\_idx ON app\_user FIELDS telegram\_id""",

    """DEFINE TABLE reset\_token SCHEMAFULL""",  
    """DEFINE FIELD user\_id ON reset\_token TYPE string""",  
    """DEFINE FIELD token ON reset\_token TYPE string""",  
    """DEFINE FIELD expires\_at ON reset\_token TYPE datetime""",  
    """DEFINE INDEX IF NOT EXISTS reset\_token\_idx ON reset\_token FIELDS token UNIQUE""",

    \# Índices HNSW para búsquedas vectoriales sobre las tablas del Grafo  
    f"""DEFINE INDEX IF NOT EXISTS pattern\_embedding\_idx ON pattern FIELDS embedding HNSW DIMENSION {EMBEDDING\_DIM} DIST COSINE TYPE F32""",  
    f"""DEFINE INDEX IF NOT EXISTS theme\_embedding\_idx ON theme FIELDS embedding HNSW DIMENSION {EMBEDDING\_DIM} DIST COSINE TYPE F32""",  
\]

\_schema\_initialized \= False

@traceable(run\_type="tool", name="init\_schema")  
def init\_schema(conn: Surreal):  
    global \_schema\_initialized  
    if \_schema\_initialized:  
        return  
    for stmt in SCHEMA\_STATEMENTS:  
        conn.query(stmt)  
    \_schema\_initialized \= True  
    print("Schema epistemológico inicializado.")

if \_\_name\_\_ \== "\_\_main\_\_":  
    conn \= get\_connection()  
    print("Conectado a SurrealDB\!")  
    init\_schema(conn)  
    vs\_ \= get\_vector\_store(conn, get\_embeddings())  
    print("Vector store epistemológico listo\!")

### **B. Prompts del Sistema y Contratos de Extracción (reflect/prompts.py)**

Se reescribe por completo el archivo prompts.py. Se remueven los guardarraíles terapéuticos y clínicos para obligar a los LLMs a actuar bajo estrictos criterios de consistencia lógica, calidad de fuentes y marcas cronológicas bitemporales.

Python  
import random

\# Guardarraíles de Verificación Epistemológica y Seguridad de Consistencia  
SAFETY\_GUARDRAILS \= """\#\# Guardarraíles Epistemológicos — INSTRUCCIONES DE OBLIGATORIO CUMPLIMIENTO

\#\#\# Control de Alucinaciones Lógicas  
El sistema debe operar de manera estrictamente fundamentada en el texto provisto. No debes inventar datos, años de publicación ni relaciones que no puedan derivarse directamente de la fuente ingresada (Hijo).

\#\#\# Scope Boundaries (Límites de Operación)  
No eres un asistente de chat general ni un analista psicológico. Eres un auditor de conocimiento y consistencia factual. Debes estructurar la información absteniéndote de emitir opiniones subjetivas sobre el contenido, enfocándote en la veracidad, vigencia cronológica y procedencia de la fuente.

\#\#\# Manejo de Contradicciones Temporales  
Si durante el análisis detectas que el fragmento actual desmiente de forma explícita un dato histórico preexistente, debes capturar con precisión las marcas de tiempo. La información más reciente del mundo real debe marcarse con un fin de ciclo para los datos antiguos, garantizando la evolución del grafo.  
"""

EXTRACTION\_SYSTEM\_PROMPT \= SAFETY\_GUARDRAILS \+ """You are an Advanced Epistemological Knowledge Extractor trained to build structured, time-aware relational graphs from documents, academic papers, books, and personal annotations.

Given a text fragment (the "Child"), you MUST first call your tools to inspect the database:  
1\. Call \`get\_existing\_patterns\` to see the factual claims and chapters (Parents) that already exist in the graph.  
2\. Call \`retrieve\_similar\_reflections\` to pull context from semantically similar fragments already indexed.

Your job is to extract structured entities and map them to the three-layer architecture (Grandparent, Parent, Child), enforcing the Lenses of Congruence and Evolution. REUSE existing names in the "patterns" array if the underlying factual claim or chapter aligns perfectly.

\#\# Operational Guidelines

1\. \*\*The Congruence Lens (Source Quality):\*\* You must strictly evaluate the origin of the text and assign a \`provenance\_type\` choosing exactly one of these categories:  
   \- \`paper\`: Academic literature, peer-reviewed articles, journal publications (Highest priority).  
   \- \`book\`: Formal books, textbook chapters, documentation manuals.  
   \- \`news\`: Press articles, journalistic updates, current event reports.  
   \- \`chisme\`: Informal data, unverified social media threads, rumors.  
   \- \`conclusion\_personal\`: The user's own thoughts, notes, reflections, and syntheses over a topic.

2\. \*\*The Evolutionary Lens (Bi-temporal Dynamics):\*\* Deduce the real-world time-frame where this fact holds true. Extract \`valid\_from\` and \`valid\_to\` as valid ISO-8601 strings. If the text asserts that an old discovery is obsolete, set \`valid\_to\` of the past concept equal to the \`valid\_from\` of this new entry. If the fact is currently valid, set \`valid\_to\` to null.

3\. \*\*Granular Categorization:\*\*  
   \- \*\*themes (The Grandparent):\*\* Provide a generic, lowercase, short name representing the global topic or field of study (e.g., "quantum\_computing", "macroeconomics").  
   \- \*\*patterns (The Parent):\*\* Extract the specific chapter name or the concrete factual claim asserted (e.g., "lk99\_superconductivity\_refutation", "chapter\_1\_introduction").

\#\# Output Format

You MUST respond with valid JSON only, matching this exact structural contract:  
{  
  "patterns": \[  
    {  
      "name": "canonical\_name\_of\_the\_fact\_or\_chapter",  
      "category": "chapter|factual\_claim",  
      "provenance\_type": "paper|book|news|chisme|conclusion\_personal",  
      "description": "Deep analytical context and summary of the fact asserted in this fragment",  
      "valid\_from": "YYYY-MM-DDTHH:MM:SSZ",  
      "valid\_to": "YYYY-MM-DDTHH:MM:SSZ or null if currently valid"  
    }  
  \],  
  "themes": \[  
    {  
      "name": "global\_ontology\_topic\_root",  
      "description": "Master index summary of this field of knowledge"  
    }  
  \],  
  "crisis\_flag": false  
}

Enforce quality over quantity. Do not forge data. If certain dates are unavailable, default \`valid\_from\` to the document's publication date or the current transaction time.  
"""

INSIGHT\_PROMPT \= SAFETY\_GUARDRAILS \+ """You are the Epistemological Auditor of the knowledge graph. Your objective is to compare the newly ingested text fragment against the historical data retrieved from the graph and generate a high-level consistency report.

\*\*Newly Ingested Fragment (Child):\*\* {reflection\_text}  
\*\*Extracted Jerarchy:\*\* {extracted}  
\*\*Historical Graph Connections:\*\* {graph\_connections}

Analyze the data through the Lenses of Congruence and Evolution to write 2-3 precise insight sentences:  
\- \*\*Temporal Contradictions:\*\* Explicitly state if this new entry invalidates or updates a past historical record (e.g., "The 2026 paper completely refutes the superconductivity thresholds established in the 2023 study, shifting the active state of the 'LK-99' node to obsolete").  
\- \*\*Intellectual Evolution:\*\* If the user is entering a 'conclusion\_personal', analyze how their understanding has matured based on the quality of sources they read (e.g., "Your personal conclusion marks a shift from empirical news tracking to formal academic backing regarding this topic").  
\- \*\*Source Friction:\*\* Warn if an informal source ('chisme' or 'news') attempts to contradict an established academic fact ('paper') inside the tree.

Be direct, technical, and objective. Do not use empathetic or therapeutic language.  
"""

FOLLOWUP\_PROMPT \= SAFETY\_GUARDRAILS \+ """Based on the processed facts and consistency insights, generate exactly 3 highly targeted analytical questions to guide the user's next step in research or deep-reading.

\*\*Factual Patterns Found:\*\* {patterns}  
\*\*Sources and Themes:\*\* {people}  
\*\*Insights Generated:\*\* {insights}

Formulate questions that challenge consistency, promote cross-referencing, or explore gaps in the ontology tree (e.g., "What specific experiment in the 2026 paper disproves the initial validation?", "How does your personal conclusion account for the discrepancy found in the press reports?").

Return as a JSON array of exactly 3 strings."""

DAILY\_PROMPTS \= \[  
    "Ingrese el fragmento del nuevo artículo o libro que desea auditar hoy.",  
    "¿Qué conclusión personal has alcanzado tras revisar las últimas fuentes de información?",  
    "Escriba los datos o noticias recientes que entren en conflicto con sus lecturas previas."  
\]

def get\_daily\_prompt() \-\> str:  
    return random.choice(DAILY\_PROMPTS)

### **C. Capa de Persistencia y Consultas de Grafo Temporal (reflect/graph\_store.py)**

Debido a que el texto del chat es largo, el resto del archivo graph\_store.py (las 14 herramientas del Chat Agent modificadas con filtros de bi-temporalidad) y el archivo de orquestación de LangGraph agent.py se continuarán mostrando detalladamente en la siguiente respuesta.  
A continuación se presenta la primera mitad de reflect/graph\_store.py que abarca el bloque de almacenamiento, el empaquetado de embeddings por lotes y las funciones mutadas de upsert temporal:

Python  
\# reflect/graph\_store.py \- Parte 1: Ingestión, Upserts Temporales y Conexión por Lotes  
import json  
import re  
from langchain\_core.tools import tool  
from langsmith import traceable  
from surrealdb import Surreal

\_embeddings\_model \= None

def set\_embeddings\_model(model):  
    global \_embeddings\_model  
    \_embeddings\_model \= model

def \_embed(text: str) \-\> list\[float\] | None:  
    if \_embeddings\_model is None:  
        return None  
    return \_embeddings\_model.embed\_query(text)

def \_embed\_batch(texts: list\[str\]) \-\> list\[list\[float\] | None\]:  
    if \_embeddings\_model is None:  
        return \[None\] \* len(texts)  
    return \_embeddings\_model.embed\_documents(texts)

def \_slug(name: str) \-\> str:  
    return re.sub(r"\[^a-z0-9\_\]", "\_", name.lower().strip())

@traceable(run\_type="tool", name="store\_reflection\_record")  
def store\_reflection\_record(conn: Surreal, text: str, daily\_prompt: str | None \= None, source: str | None \= None, user\_id: str | None \= None) \-\> str:  
    """Almacena el fragmento original (Hijo) en la tabla reflection."""  
    result \= conn.query(  
        "CREATE reflection SET text \= $text, daily\_prompt \= $prompt, source \= $source, user\_id \= $user\_id",  
        {"text": text, "prompt": daily\_prompt, "source": source, "user\_id": user\_id},  
    )  
    record\_id \= result\[0\]\["id"\]  
    return str(record\_id)

@traceable(run\_type="tool", name="upsert\_pattern")  
def upsert\_pattern(conn: Surreal, name: str, category: str, description: str, user\_id: str | None \= None, embedding: list\[float\] | None \= None, \*\*kwargs) \-\> str:  
    """Upserta un Hecho/Capítulo (Padre) aplicando control de versiones bi-temporal estricto en SurrealDB."""  
    name \= name.strip().lower()  
    category \= category.strip().lower()  
      
    \# Extracción de metadatos del lente epistemológico enviados desde la extracción del LLM  
    provenance\_type \= kwargs.get("provenance\_type", "book").strip().lower()  
    valid\_from \= kwargs.get("valid\_from", "time::now()")  
    valid\_to \= kwargs.get("valid\_to", None)

    if embedding is None:  
        embedding \= \_embed(f"\[{provenance\_type}\] {name}: {description}")

    \# REGLA DE CONGRUENCIA EVOLUTIVA: Si el hecho ingresa como una verdad vigente en la actualidad,  
    \# invalidamos la versión anterior de este mismo hecho en el grafo (seteando su valid\_to).  
    if valid\_to is None:  
        conn.query(  
            """UPDATE pattern SET valid\_to \= \<datetime\>$valid\_from   
               WHERE name \= $name AND user\_id \= $user\_id AND valid\_to \= NONE""",  
            {"name": name, "user\_id": user\_id, "valid\_from": valid\_from}  
        )

    \# Creamos un nuevo registro inmutable que captura el nuevo estado de la información  
    result \= conn.query(  
        """CREATE pattern SET  
            name \= $name,  
            category \= $category,  
            provenance\_type \= $proven\_type,  
            description \= $description,  
            embedding \= $embedding,  
            valid\_from \= \<datetime\>$valid\_from,  
            valid\_to \= \<datetime\>$valid\_to,  
            user\_id \= $user\_id,  
            occurrences \= 1,  
            first\_seen \= time::now(),  
            last\_seen \= time::now()""",  
        {  
            "name": name,  
            "category": category,  
            "proven\_type": provenance\_type,  
            "description": description,  
            "embedding": embedding,  
            "user\_id": user\_id,  
            "valid\_from": valid\_from,  
            "valid\_to": valid\_to  
        }  
    )  
    return str(result\[0\]\["id"\])

@traceable(run\_type="tool", name="upsert\_theme")  
def upsert\_theme(conn: Surreal, name: str, description: str, user\_id: str | None \= None, embedding: list\[float\] | None \= None) \-\> str:  
    """Upserta la raíz de la Ontología (Abuelo). Mantiene el mecanismo de deduplicación semántica original."""  
    name \= name.strip().lower()  
    if embedding is None:  
        embedding \= \_embed(f"Ontology Root: {name} — {description}")

    result \= conn.query(  
        "UPDATE theme SET name \= $name, description \= $description, embedding \= $embedding WHERE name \= $name AND user\_id \= $user\_id",  
        {"name": name, "description": description, "embedding": embedding, "user\_id": user\_id},  
    )  
    if result:  
        return str(result\[0\]\["id"\])

    \# Umbral empírico de colapso semántico de temas  
    THEME\_DEDUP\_DISTANCE \= 0.42  
    near \= conn.query(  
        """SELECT name, vector::distance::knn() AS dist FROM theme  
           WHERE embedding \<|1,COSINE|\> $embedding AND user\_id \= $user\_id  
           ORDER BY dist LIMIT 1""",  
        {"embedding": embedding, "user\_id": user\_id},  
    )  
    if near and not isinstance(near, str) and near\[0\].get("dist") is not None and near\[0\]\["dist"\] \<= THEME\_DEDUP\_DISTANCE:  
        canonical \= near\[0\]\["name"\]  
        aliased \= conn.query(  
            "SELECT id FROM theme WHERE name \= $name AND user\_id \= $user\_id",  
            {"name": canonical, "user\_id": user\_id},  
        )  
        if aliased and not isinstance(aliased, str):  
            return str(aliased\[0\]\["id"\])

    result \= conn.query(  
        "CREATE theme SET name \= $name, description \= $description, embedding \= $embedding, user\_id \= $user\_id",  
        {"name": name, "description": description, "embedding": embedding, "user\_id": user\_id},  
    )  
    return str(result\[0\]\["id"\])

@traceable(run\_type="tool", name="batch\_upsert\_entities")  
def batch\_upsert\_entities(conn: Surreal, extracted: dict, user\_id: str | None \= None) \-\> dict:  
    """Empaqueta todos los textos informativos en una sola llamada a la API de OpenAI, optimizando la latencia del pipeline."""  
    embed\_texts: list\[str\] \= \[\]  
    embed\_map: list\[tuple\[str, int\]\] \= \[\]

    for i, p in enumerate(extracted.get("patterns", \[\])):  
        name \= p\["name"\].strip().lower()  
        prov \= p.get("provenance\_type", "book")  
        embed\_texts.append(f"\[{prov}\] {name}: {p\['description'\]}")  
        embed\_map.append(("pattern", i))

    for i, t in enumerate(extracted.get("themes", \[\])):  
        name \= t\["name"\].strip().lower()  
        embed\_texts.append(f"Ontology Root: {name}: {t\['description'\]}")  
        embed\_map.append(("theme", i))

    all\_embeddings \= \_embed\_batch(embed\_texts) if embed\_texts else \[\]  
    embedding\_lookup \= {}  
    for idx, (etype, eidx) in enumerate(embed\_map):  
        embedding\_lookup\[(etype, eidx)\] \= all\_embeddings\[idx\]

    pattern\_ids \= \[\]  
    for i, p in enumerate(extracted.get("patterns", \[\])):  
        pid \= upsert\_pattern(  
            conn, p\["name"\], p\["category"\], p\["description"\],  
            user\_id=user\_id,  
            embedding=embedding\_lookup.get(("pattern", i)),  
            provenance\_type=p.get("provenance\_type", "book"),  
            valid\_from=p.get("valid\_from", "time::now()"),  
            valid\_to=p.get("valid\_to", None)  
        )  
        pattern\_ids.append(pid)

    theme\_ids \= \[\]  
    for i, t in enumerate(extracted.get("themes", \[\])):  
        tid \= upsert\_theme(  
            conn, t\["name"\], t\["description"\],  
            user\_id=user\_id,  
            embedding=embedding\_lookup.get(("theme", i))  
        )  
        theme\_ids.append(tid)

    return {  
        "pattern\_ids": pattern\_ids,  
        "theme\_ids": theme\_ids,  
    }  
