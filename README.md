# lab5
# fase 1 
Cargar una señal electrocardiográfica aleatoria del dataset.
Visualizar la señal cruda.
Identificar ruido de línea base y artefactos. Explique que tipos de artefactos pueden aparecen en esta señal. Haga uso de diferentes artículos de naturaleza académica, por su puesto referencielos.

```python
[import wfdb
import matplotlib.pyplot as plt
import numpy as np
import os
import random


RUTA_DATASET = r"C:\Users\luis.rocha-s\Desktop\trabajos\a-large-scale-12-lead-electrocardiogram-database-for-arrhythmia-study-1.0.0\WFDBRecords"

def obtener_registro_aleatorio_local(ruta_base):
    print(f"Explorando directorio: {ruta_base} ... (esto puede tardar unos segundos)")
    
    
    lista_registros = []
    for root, dirs, files in os.walk(ruta_base):
        for file in files:
            if file.endswith(".hea"):
                ruta_completa = os.path.join(root, file[:-4])
                lista_registros.append(ruta_completa)
    
    if not lista_registros:
        raise FileNotFoundError("No se encontraron archivos .hea en la ruta especificada.")
    

    registro_elegido = random.choice(lista_registros)
    nombre_archivo = os.path.basename(registro_elegido)
    print(f"Paciente seleccionado aleatoriamente: {nombre_archivo}")
    
    return registro_elegido


def analizar_ecg_local():
    try:
        ruta_registro = obtener_registro_aleatorio_local(RUTA_DATASET)
        
        
        record = wfdb.rdrecord(ruta_registro)
        
       
        fs = record.fs
        senales = record.p_signal
        nombres_canales = record.sig_name 
        

        try:
            indice_canal = names_canales.index('II')
        except:
            indice_canal = 1
            
        senal_ii = senales[:, indice_canal]
        tiempo = np.arange(len(senal_ii)) / fs
        
        
        plt.figure(figsize=(14, 8))
        
        
        plt.subplot(2, 1, 1)
        plt.plot(tiempo, senal_ii, color='#2c3e50', linewidth=0.8)
        plt.title(f"ECG Crudo - Paciente: {record.record_name} (Derivación {record.sig_name[indice_canal]})")
        plt.ylabel("Amplitud (mV)")
        plt.grid(True, alpha=0.3)
        
        
        plt.figtext(0.15, 0.92, "Nota: Observe si el eje 0 fluctúa (Línea Base) o si hay 'grosor' en la línea (Ruido 50/60Hz)", 
                    fontsize=10, bbox={"facecolor":"orange", "alpha":0.2, "pad":5})


        mitad = len(tiempo) // 2
        inicio_zoom = mitad
        fin_zoom = mitad + (2 * fs) 
        
        plt.subplot(2, 1, 2)
        plt.plot(tiempo[inicio_zoom:fin_zoom], senal_ii[inicio_zoom:fin_zoom], color='#c0392b')
        plt.title("Zoom (2 segundos) - Para identificación de ruido de alta frecuencia")
        plt.xlabel("Tiempo (s)")
        plt.ylabel("mV")
        plt.grid(True, which='both', linestyle='--')
        
        plt.tight_layout()
        plt.show()
        
        print(f"Frecuencia de muestreo (fs): {fs} Hz")
        print(f"Longitud de la señal: {len(senal_ii)} muestras ({len(senal_ii)/fs:.2f} segundos)")

    except Exception as e:
        print(f"Ocurrió un error: {e}")
        print("Verifica que la ruta sea correcta y que tengas permisos de lectura.")

if __name__ == "__main__":
    analizar_ecg_local()]
---
```

<img width="1536" height="754" alt="fase1" src="https://github.com/user-attachments/assets/494f2d7e-9379-4252-8b11-b933a419da1b" />


# fase 2

Realice un Filtrado paso banda (0.5–40 Hz). Porque se utiliza este rango de frecuencia? Se aplica un filtro FIR o IIR, porque?
Aplicar una normalización de escala a la señal. ¿Por qué
Aplicar un corte de ruido de línea base a la señal. ¿Que técnicas existen para tal fin?
Aplicar un corte de artefactos a la señal. ¿Qué técnicas existen para tal fin?

```python
[import wfdb
import numpy as np
import matplotlib.pyplot as plt
from scipy.signal import butter, sosfiltfilt
import os
import random



def filtro_butterworth_bandpass(senal, fs, lowcut=0.5, highcut=40.0, orden=4):
    """
    Aplica un filtro pasa-banda Butterworth bidireccional (fase cero).
    """
    nyquist = 0.5 * fs
    low = lowcut / nyquist
    high = highcut / nyquist
    

    sos = butter(orden, [low, high], btype='band', output='sos')
    

    senal_filtrada = sosfiltfilt(sos, senal)
    return senal_filtrada

def normalizar_senal(senal):
    """
    Normalización Z-score (Estandarización): Media 0, Desviación Estándar 1.
    O Min-Max (0 a 1). Aquí usaremos Min-Max para visualización clara.
    """

    min_val = np.min(senal)
    max_val = np.max(senal)
    senal_norm = (senal - min_val) / (max_val - min_val)
    

    
    return senal_norm


RUTA_DATASET = r"C:\Users\luis.rocha-s\Desktop\trabajos\a-large-scale-12-lead-electrocardiogram-database-for-arrhythmia-study-1.0.0\WFDBRecords"

def procesar_ecg():

    archivos_hea = []
    for root, dirs, files in os.walk(RUTA_DATASET):
        for file in files:
            if file.endswith(".hea"):
                archivos_hea.append(os.path.join(root, file[:-4]))
    
    ruta_registro = random.choice(archivos_hea)
    record = wfdb.rdrecord(ruta_registro)
    fs = record.fs
    

    try:
        idx = record.sig_name.index('II')
    except:
        idx = 1
    
    senal_cruda = record.p_signal[:, idx]

    muestras = int(10 * fs)
    senal_cruda = senal_cruda[:muestras]
    tiempo = np.arange(len(senal_cruda)) / fs


    senal_filtrada = filtro_butterworth_bandpass(senal_cruda, fs, lowcut=0.5, highcut=40.0)
    

    senal_final = normalizar_senal(senal_filtrada)

    plt.figure(figsize=(12, 10))
    

    plt.subplot(3, 1, 1)
    plt.plot(tiempo, senal_cruda, color='#95a5a6')
    plt.title(f"1. Señal Cruda (Paciente: {record.record_name})")
    plt.ylabel("mV")
    plt.grid(True, alpha=0.3)
    

    plt.subplot(3, 1, 2)
    plt.plot(tiempo, senal_filtrada, color='#2980b9')
    plt.title("2. Señal Filtrada (Butterworth 0.5-40Hz | Fase Cero)")
    plt.ylabel("mV")
    plt.grid(True, alpha=0.3)
    
 
    plt.subplot(3, 1, 3)
    plt.plot(tiempo, senal_final, color='#27ae60')
    plt.title("3. Señal Normalizada [0 - 1]")
    plt.ylabel("Amplitud Norm.")
    plt.xlabel("Tiempo (s)")
    plt.grid(True, alpha=0.3)
    
    plt.tight_layout()
    plt.show()
    
    print(f"Proceso completado para registro: {record.record_name}")
    print("Filtro aplicado: Butterworth Pasa-banda (0.5-40Hz) con corrección de fase (filtfilt).")

if __name__ == "__main__":
    procesar_ecg()]
---
```

<img width="1536" height="754" alt="fase2" src="https://github.com/user-attachments/assets/a543c2da-496e-4d68-ba09-f2f685ace0f8" />



# fase 3
Realice una detección de picos R utilizando un algoritmo específico. ¿Qué algoritmo se ha utilizado? ¿Por qué? ¿Qué ventajas y desventajas tiene? Que tecnicas matematicas se han utilizado para el algoritmo?
Calcular intervalos RR y frecuencia cardíaca instantánea. Que es una frecuencia cardíaca instantánea? ¿Por qué es importante?
Segmentar la señal en intervalos de tiempo correspondientes a cada complejo QRS. ¿Que técnica utilizó y cual es la base matemática en la que se basó?

```python
[import wfdb
import numpy as np
import matplotlib.pyplot as plt
from scipy.signal import butter, sosfiltfilt, find_peaks
import os
import random


RUTA_DATASET = r"C:\Users\luis.rocha-s\Desktop\trabajos\a-large-scale-12-lead-electrocardiogram-database-for-arrhythmia-study-1.0.0\WFDBRecords"


def filtro_bandpass(senal, fs, low=0.5, high=40.0):
    sos = butter(4, [low, high], btype='band', fs=fs, output='sos')
    return sosfiltfilt(sos, senal)

def normalizar(senal):
    return (senal - np.min(senal)) / (np.max(senal) - np.min(senal))



def pan_tompkins_simplificado(senal, fs):
    """
    Implementación de los pasos matemáticos clave de Pan-Tompkins
    para preparar la señal para la detección de picos.
    """

    derivada = np.gradient(senal)
    

    cuadrada = derivada ** 2
    

    ancho_ventana = int(0.150 * fs)
    ventana = np.ones(ancho_ventana) / ancho_ventana
    integrada = np.convolve(cuadrada, ventana, mode='same')
    

    integrada_norm = normalizar(integrada)
    
    return integrada_norm

def detectar_picos(senal_integrada, fs):
    """
    Utiliza un umbral adaptativo simple sobre la señal integrada.
    """

    distancia_minima = int(0.2 * fs)

    picos, _ = find_peaks(senal_integrada, height=0.3, distance=distancia_minima)
    return picos

def segmentar_latidos(senal, picos, fs, pre_ms=200, post_ms=400):
    """
    Segmenta la señal alrededor de cada pico R detectado.
    """
    pre_samples = int((pre_ms / 1000) * fs)
    post_samples = int((post_ms / 1000) * fs)
    
    segmentos = []
    
    for pico in picos:
        inicio = pico - pre_samples
        fin = pico + post_samples
        

        if inicio >= 0 and fin < len(senal):
            segmento = senal[inicio:fin]
            segmentos.append(segmento)
            

    return np.array(segmentos), pre_samples


def ejecutar_fase_3():

    archivos_hea = []
    for root, dirs, files in os.walk(RUTA_DATASET):
        for file in files:
            if file.endswith(".hea"):
                archivos_hea.append(os.path.join(root, file[:-4]))
    
    if not archivos_hea:
        print("No se encontraron archivos .hea")
        return

    ruta_registro = random.choice(archivos_hea)
    print(f"Procesando: {os.path.basename(ruta_registro)}")
    
    record = wfdb.rdrecord(ruta_registro)
    fs = record.fs
    

    try: idx = record.sig_name.index('II')
    except: idx = 1
    

    senal_cruda = record.p_signal[:int(10*fs), idx]
    tiempo = np.arange(len(senal_cruda)) / fs
    

    senal_filtrada = filtro_bandpass(senal_cruda, fs)
    senal_norm = normalizar(senal_filtrada)
    
 
    senal_integrada = pan_tompkins_simplificado(senal_norm, fs)
    

    indices_picos = detectar_picos(senal_integrada, fs)

    rr_samples = np.diff(indices_picos)

    rr_seconds = rr_samples / fs

    bpm_instantaneo = 60 / rr_seconds
    

    tiempo_bpm = tiempo[indices_picos[:-1]] + rr_seconds/2


    matriz_latidos, centro = segmentar_latidos(senal_norm, indices_picos, fs)
    

    plt.figure(figsize=(15, 10))
    

    plt.subplot(3, 1, 1)
    plt.plot(tiempo, senal_norm, label='ECG Filtrado', color='#2c3e50', lw=1)

    plt.plot(tiempo, senal_integrada, label='Pan-Tompkins (Integrada)', color='orange', alpha=0.4, ls='--')
    plt.plot(tiempo[indices_picos], senal_norm[indices_picos], 'ro', label='Picos R Detectados')
    plt.title(f"Detección de QRS (Algoritmo Pan-Tompkins) - Paciente {record.record_name}")
    plt.legend()
    plt.grid(True, alpha=0.3)
    

    plt.subplot(3, 1, 2)
    plt.plot(tiempo_bpm, bpm_instantaneo, marker='o', color='#e74c3c', linestyle='-')
    plt.title("Frecuencia Cardíaca Instantánea (Latido a Latido)")
    plt.ylabel("BPM")
    plt.xlabel("Tiempo (s)")
    plt.grid(True)
    mean_bpm = np.mean(bpm_instantaneo) if len(bpm_instantaneo) > 0 else 0
    plt.axhline(mean_bpm, color='green', linestyle='--', label=f'Promedio: {mean_bpm:.1f} BPM')
    plt.legend()
    

    plt.subplot(3, 1, 3)
    eje_latido = (np.arange(matriz_latidos.shape[1]) - centro) / fs
    for latido in matriz_latidos:
        plt.plot(eje_latido, latido, alpha=0.3, color='#3498db')
    plt.plot(eje_latido, np.mean(matriz_latidos, axis=0), color='black', lw=2, label='Latido Promedio')
    plt.title("Segmentación y Alineación de Latidos (Sincronizados en pico R)")
    plt.xlabel("Tiempo respecto al pico R (s)")
    plt.xlim(-0.2, 0.4) 
    plt.legend()
    plt.grid(True)
    
    plt.tight_layout()
    plt.show()
    

    print("\n--- RESULTADOS FASE 3 ---")
    print(f"Total picos detectados: {len(indices_picos)}")
    print(f"Intervalos RR promedio: {np.mean(rr_seconds):.3f} s")
    print(f"Frecuencia Cardíaca Promedio: {mean_bpm:.2f} BPM")
    if len(bpm_instantaneo) > 0:
        print(f"Rango BPM: {np.min(bpm_instantaneo):.1f} - {np.max(bpm_instantaneo):.1f} (Indicador de variabilidad)")

if __name__ == "__main__":
    ejecutar_fase_3()]
---
```

<img width="1536" height="754" alt="fase3" src="https://github.com/user-attachments/assets/8dc5ff31-4f95-4c02-b7ef-74282f78fc49" />


# fase 4

Para cada sujeto del conjunto de datos, calcule las siguientes características:
Frecuencia cardíaca promedio.
Frecuencia cardíaca máxima.
Frecuencia cardíaca mínima.
Intervalo RR promedio.
Intervalo RR máximo.
Intervalo RR mínimo.
Coeficiente de variación de la frecuencia cardíaca.
Número de latidos
Existen otras características que se pueden calcular, ¿cuáles son? Referencie al menos 3 artículos de naturaleza académica.
Forme una tabla con las características calculadas para cada sujeto. Cada fila corresponde a un sujeto y cada columna corresponde a una característica.
Determine si cada característica es paramétrica o no. Se recomienda utilizar técnicas estadísticas para determinar si una característica es paramétrica o no.
Con la información de parametricidad de la variable, determine si esta tiene diferencias estadísticamente para las personas con arritmias y las personas sin arritmias.
Utilizando un algoritmo de regresión logística, plantee un __modelo estadístico de clasificació__n. ¿Qué es una regresión logística? ¿Como se puede calcular? Que es un modelo estadístico de clasificación?









```python
[import wfdb
import numpy as np
import pandas as pd
from scipy.signal import butter, sosfiltfilt, find_peaks
import os
import multiprocessing
from tqdm import tqdm


RUTA_DATASET = r"C:\Users\luis.rocha-s\Desktop\trabajos\a-large-scale-12-lead-electrocardiogram-database-for-arrhythmia-study-1.0.0\WFDBRecords"


ruta_escritorio = os.path.join(os.path.expanduser("~"), "Desktop")
ARCHIVO_SALIDA = os.path.join(ruta_escritorio, "dataset_FINAL_45k.csv")


def filtro_bandpass(senal, fs):
    sos = butter(4, [0.5, 40.0], btype='band', fs=fs, output='sos')
    return sosfiltfilt(sos, senal)

def detectar_picos_rapido(senal, fs):
    derivada = np.gradient(senal)
    cuadrada = derivada ** 2
    w_size = int(0.150 * fs)
    ventana = np.ones(w_size) / w_size
    integrada = np.convolve(cuadrada, ventana, mode='same')
    
    min_val, max_val = np.min(integrada), np.max(integrada)
    if max_val - min_val == 0: return [] 
    integrada = (integrada - min_val) / (max_val - min_val)
    
    picos, _ = find_peaks(integrada, height=0.3, distance=int(0.2 * fs))
    return picos


def procesar_un_paciente(ruta_archivo):
    try:
        header = wfdb.rdheader(ruta_archivo)
        
       
        dx_code = "Desconocido"
        for comment in header.comments:
            if comment.startswith('Dx:'):
                dx_code = comment.split(':')[1].strip()
                break
        
 
        canales = header.sig_name
        try: idx = canales.index('II')
        except: idx = 0
            
        record = wfdb.rdrecord(ruta_archivo, channels=[idx])
        fs = record.fs
        senal = record.p_signal[:, 0]
        

        limit_samples = min(len(senal), int(60 * fs))
        senal = senal[:limit_samples]

 
        senal_filt = filtro_bandpass(senal, fs)
        picos = detectar_picos_rapido(senal_filt, fs)
        
        if len(picos) < 5: return None 

   
        rr_seconds = np.diff(picos) / fs
        bpm_inst = 60 / rr_seconds
        
        if len(bpm_inst) == 0: return None

        return {
            'ID': header.record_name,
            'Dx': dx_code,
            'FS': fs,
            'Num_Latidos': len(picos),
            'BPM_Promedio': np.mean(bpm_inst),
            'BPM_Max': np.max(bpm_inst),
            'BPM_Min': np.min(bpm_inst),
            'RR_Promedio': np.mean(rr_seconds),
            'RR_Max': np.max(rr_seconds),
            'RR_Min': np.min(rr_seconds),
            'RR_Varianza': np.var(rr_seconds),
            'CV_RR': (np.std(rr_seconds) / np.mean(rr_seconds)) * 100,
            'RMSSD': np.sqrt(np.mean(np.diff(rr_seconds) ** 2))
        }

    except Exception:
        return None


def ejecutar_full_dataset():
    print(f" Iniciando escaneo masivo en: {RUTA_DATASET}")
    archivos = []
    for root, dirs, files in os.walk(RUTA_DATASET):
        for file in files:
            if file.endswith(".hea"):
                archivos.append(os.path.join(root, file[:-4]))
    
    total_files = len(archivos)
    print(f" Se encontraron {total_files} pacientes. Preparando motores...")
    

    columnas = ['ID', 'Dx', 'FS', 'Num_Latidos', 'BPM_Promedio', 'BPM_Max', 
                'BPM_Min', 'RR_Promedio', 'RR_Max', 'RR_Min', 
                'RR_Varianza', 'CV_RR', 'RMSSD']
    
    pd.DataFrame(columns=columnas).to_csv(ARCHIVO_SALIDA, index=False)
    
    num_cores = multiprocessing.cpu_count()
    print(f" Procesando con {num_cores} núcleos en paralelo.")
    print("Guardando progresivamente en lotes de 1000...")

    lote_temporal = []
    contador_global = 0
    
    with multiprocessing.Pool(processes=num_cores) as pool:

        for resultado in tqdm(pool.imap_unordered(procesar_un_paciente, archivos), total=total_files):
            if resultado is not None:
                lote_temporal.append(resultado)
                contador_global += 1
            

            if len(lote_temporal) >= 1000:
                df_chunk = pd.DataFrame(lote_temporal)

                df_chunk.to_csv(ARCHIVO_SALIDA, mode='a', header=False, index=False)
                lote_temporal = [] 
                

        if lote_temporal:
            df_chunk = pd.DataFrame(lote_temporal)
            df_chunk.to_csv(ARCHIVO_SALIDA, mode='a', header=False, index=False)

    print(f"\n ¡MISIÓN CUMPLIDA!")
    print(f" Archivo final disponible en tu Escritorio: {ARCHIVO_SALIDA}")
    print(f" Total de pacientes procesados válidos: {contador_global}")

if __name__ == '__main__':
    ejecutar_full_dataset()]
---
```

```python
[import pandas as pd
import numpy as np
import seaborn as sns
import matplotlib.pyplot as plt
from scipy import stats
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import classification_report, confusion_matrix, accuracy_score


ARCHIVO_CSV = r"C:\Users\luis.rocha-s\Desktop\dataset_FINAL_45k.csv"

print(" Cargando dataset (esto puede tomar unos segundos)...")
try:
    df = pd.read_csv(ARCHIVO_CSV)
    print(f" ¡Archivo cargado con éxito! {len(df)} pacientes encontrados.")
except FileNotFoundError:
    print(f" Error: No se encuentra el archivo en: {ARCHIVO_CSV}")
    exit()


print(" Clasificando pacientes (Sano vs. Arritmia)...")
df['Etiqueta'] = df['Dx'].apply(lambda x: 0 if '426783006' in str(x) else 1)


df = df.replace([np.inf, -np.inf], np.nan).dropna()

print("\n --- RESUMEN DE CLASES ---")
print(df['Etiqueta'].value_counts().rename({0: 'Sano (Normal)', 1: 'Con Arritmia'}))


features = ['BPM_Promedio', 'CV_RR', 'RMSSD', 'RR_Varianza', 'BPM_Max', 'BPM_Min']

print("\n" + "="*70)
print(" ANÁLISIS DE PARAMETRICIDAD Y PRUEBAS DE HIPÓTESIS")
print("="*70)

resultados_stats = []

for col in features:

    stat, p_norm = stats.normaltest(df[col])
    es_parametrica = "SI" if p_norm > 0.05 else "NO"
    
 
    grupo_sano = df[df['Etiqueta'] == 0][col]
    grupo_enfermo = df[df['Etiqueta'] == 1][col]
    

    if es_parametrica == "SI":

        stat_dif, p_dif = stats.ttest_ind(grupo_sano, grupo_enfermo)
        nombre_test = "T-Student"
    else:

        stat_dif, p_dif = stats.mannwhitneyu(grupo_sano, grupo_enfermo)
        nombre_test = "Mann-Whitney U"
        
    significancia = "**SIGNIFICATIVA**" if p_dif < 0.05 else "No significativa"
    
    print(f"\n🔹 Variable: {col}")
    print(f"   -> ¿Es paramétrica?: {es_parametrica} (p={p_norm:.2e})")
    print(f"   -> Diferencia entre grupos: {significancia}")
    print(f"      (Test usado: {nombre_test}, p-value={p_dif:.2e})")


print("\n" + "="*70)
print(" ENTRENANDO MODELO DE REGRESIÓN LOGÍSTICA")
print("="*70)

X = df[features]
y = df['Etiqueta']

X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)


scaler = StandardScaler()
X_train_scaled = scaler.fit_transform(X_train)
X_test_scaled = scaler.transform(X_test)


modelo = LogisticRegression(max_iter=1000)
modelo.fit(X_train_scaled, y_train)


y_pred = modelo.predict(X_test_scaled)
acc = accuracy_score(y_test, y_pred)

print(f"\n PRECISIÓN DEL MODELO (ACCURACY): {acc*100:.2f}%")
print(f"   Interpretación: El algoritmo diagnostica correctamente al {acc*100:.1f}% de los pacientes.")

print("\n Matriz de Confusión (Verdaderos vs Predichos):")
cm = confusion_matrix(y_test, y_pred)
print(cm)
print("( [Sanos OK,   Falsos Positivos] )")
print("( [Falsos Neg, Arritmias OK]   )")


coeficientes = pd.DataFrame({
    'Variable': features,
    'Peso (Coeficiente)': modelo.coef_[0]
})
coeficientes = coeficientes.sort_values(by='Peso (Coeficiente)', ascending=False)

plt.figure(figsize=(10, 6))
sns.barplot(x='Peso (Coeficiente)', y='Variable', data=coeficientes, palette='viridis')
plt.title('¿Qué variables pesan más en el diagnóstico?')
plt.xlabel('Peso (Positivo = Indica Arritmia | Negativo = Indica Salud)')
plt.axvline(0, color='black', linestyle='--')
plt.grid(True, alpha=0.3)
plt.tight_layout()
plt.show()]
---
```
