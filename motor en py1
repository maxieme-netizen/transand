import math
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from fastapi.responses import FileResponse
from pydantic import BaseModel

app = FastAPI(title="Simulador Transporte Hidráulico Arena - Vaca Muerta")

app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_methods=["*"],
    allow_headers=["*"],
)

MATERIALES_CURVA = {
    "goma": {"nombre": "Goma Antiabrasiva (5D)", "factor": 0.28, "vida_base": 6500},
    "hdpe": {"nombre": "HDPE / Poliuretano", "factor": 0.48, "vida_base": 3800},
    "acero": {"nombre": "Acero al Carbono", "factor": 1.00, "vida_base": 1800},
}


class ParametrosSistema(BaseModel):
    modo_auto_control: bool = True
    camiones_hora: float = 7.3
    conductos_activos: int = 3
    distancia_total_km: float = 3.0
    cota_ruta_m: float = 420.0
    cota_media_m: float = 385.0
    cota_pozo_m: float = 350.0
    velocidad_slurry_ms: float = 3.0
    concentracion_vol_pct: float = 15.0
    densidad_grano_kg_m3: float = 2650.0
    densidad_aparente_kg_m3: float = 1600.0
    demanda_blender_th: float = 220.0
    autonomia_tolva_ruta_min: float = 45.0
    autonomia_tolva_media_min: float = 30.0
    autonomia_tolva_pozo_min: float = 25.0
    nivel_tolva_ruta_pct: float = 65.0
    nivel_tolva_media_pct: float = 60.0
    nivel_tolva_pozo_pct: float = 70.0
    material_curvas: str = "goma"
    solar_fv_kwp: float = 350.0
    factor_radiacion_solar: float = 0.82
    calentamiento_solar_c: float = 24.0
    eficiencia_recuperacion_agua: float = 0.94
    diametro_envio_mm: float = 200.0
    diametro_retorno_mm: float = 250.0
    evento_ariete_activo: bool = False


@app.get("/")
def root():
    return FileResponse("index.html")


@app.post("/api/simular")
def simular(p: ParametrosSistema):
    d_envio = max(0.10, p.diametro_envio_mm / 1000.0)
    d_retorno = max(0.10, p.diametro_retorno_mm / 1000.0)
    a_envio = math.pi * (d_envio / 2.0) ** 2
    a_retorno = math.pi * (d_retorno / 2.0) ** 2

    densidad_grano_kg_m3 = max(1800.0, min(3500.0, float(p.densidad_grano_kg_m3)))
    densidad_agua_kg_m3 = 1000.0
    densidad_aparente_kg_m3 = max(1000.0, min(2200.0, float(p.densidad_aparente_kg_m3)))
    rho_grano_tm3 = densidad_grano_kg_m3 / 1000.0
    rho_ap_tm3 = densidad_aparente_kg_m3 / 1000.0

    ton_por_batea = 30.0
    km_ida_vuelta_batea = max(2.0, p.distancia_total_km * 2.2)

    conductos = max(1, min(3, int(p.conductos_activos)))
    vel = max(0.5, float(p.velocidad_slurry_ms))
    conc = max(1.0, min(35.0, float(p.concentracion_vol_pct)))
    cam_h = max(0.0, float(p.camiones_hora))
    accion_control = "Manual sin modulación"

    c_frac_ref = conc / 100.0
    v_critica = round(
        max(1.8, 2.15 * ((d_envio / 0.20) ** 0.35) * (1.0 + 0.35 * c_frac_ref)), 2
    )

    if p.modo_auto_control:
        cap_1_linea = (a_envio * 2.85 * 3600.0) * 0.14 * rho_grano_tm3
        if p.demanda_blender_th <= cap_1_linea * 1.05:
            conductos = 1
        elif p.demanda_blender_th <= cap_1_linea * 2.10:
            conductos = 2
        else:
            conductos = 3

        c_obj = conc / 100.0
        denom = max(1e-6, conductos * a_envio * 3600.0 * c_obj * rho_grano_tm3)
        vel_necesaria = p.demanda_blender_th / denom

        if vel_necesaria < 2.60:
            vel = 2.60
            conc = max(
                6.0,
                round(
                    (p.demanda_blender_th / (conductos * a_envio * 3600.0 * vel * rho_grano_tm3))
                    * 100.0,
                    1,
                ),
            )
        elif vel_necesaria > 3.45:
            vel = 3.45
            conc = min(
                22.0,
                round(
                    (p.demanda_blender_th / (conductos * a_envio * 3600.0 * vel * rho_grano_tm3))
                    * 100.0,
                    1,
                ),
            )
        else:
            vel = round(vel_necesaria, 2)

        cam_h = round(p.demanda_blender_th / ton_por_batea, 1)
        accion_control = f"AUTO-PLC: {conductos} ducto(s) | {vel} m/s | {conc}% vol | {cam_h} cam/h"

    c_frac = conc / 100.0
    rho_slurry = densidad_agua_kg_m3 * (1.0 - c_frac) + densidad_grano_kg_m3 * c_frac
    conc_masica_pct = round(
        ((c_frac * densidad_grano_kg_m3) / max(1e-6, rho_slurry)) * 100.0, 1
    )

    factor_temp = max(0.84, 1.08 - 0.0065 * p.calentamiento_solar_c)

    q_cano_m3s = a_envio * vel
    q_cano_m3h = q_cano_m3s * 3600.0
    q_pulpa_total_m3h = q_cano_m3h * conductos

    ton_total_th = q_pulpa_total_m3h * c_frac * rho_grano_tm3
    ton_dia = round(ton_total_th * 24.0, 0)

    # Dimensionamiento automático de tolvas (capacidad útil en t y m³ según autonomía objetivo)
    tasa_ref_ruta_th = max(30.0, max(ton_total_th, cam_h * ton_por_batea))
    tasa_ref_media_th = max(30.0, ton_total_th)
    tasa_ref_pozo_th = max(30.0, p.demanda_blender_th)

    tolva_ruta_ton = round(tasa_ref_ruta_th * (max(5.0, p.autonomia_tolva_ruta_min) / 60.0), 1)
    tolva_ruta_m3 = round(tolva_ruta_ton / max(0.5, rho_ap_tm3), 1)

    tolva_media_ton = round(tasa_ref_media_th * (max(5.0, p.autonomia_tolva_media_min) / 60.0), 1)
    tolva_media_m3 = round(tolva_media_ton / max(0.5, rho_ap_tm3), 1)

    tolva_pozo_ton = round(tasa_ref_pozo_th * (max(5.0, p.autonomia_tolva_pozo_min) / 60.0), 1)
    tolva_pozo_m3 = round(tolva_pozo_ton / max(0.5, rho_ap_tm3), 1)

    niv_ruta = max(0.0, min(100.0, float(p.nivel_tolva_ruta_pct)))
    niv_media = max(0.0, min(100.0, float(p.nivel_tolva_media_pct)))
    niv_pozo = max(0.0, min(100.0, float(p.nivel_tolva_pozo_pct)))

    aut_real_ruta_min = round(((tolva_ruta_ton * (niv_ruta / 100.0)) / max(1.0, ton_total_th)) * 60.0, 1)
    aut_real_media_min = round(((tolva_media_ton * (niv_media / 100.0)) / max(1.0, ton_total_th)) * 60.0, 1)
    aut_real_pozo_min = round(((tolva_pozo_ton * (niv_pozo / 100.0)) / max(1.0, p.demanda_blender_th)) * 60.0, 1)

    # Balance de agua
    agua_pulpa_m3h = q_pulpa_total_m3h * (1.0 - c_frac)
    ef_rec = max(0.70, min(0.99, float(p.eficiencia_recuperacion_agua)))
    agua_ret_m3h = agua_pulpa_m3h * ef_rec
    agua_reposicion_m3h = max(0.0, agua_pulpa_m3h - agua_ret_m3h)
    vel_retorno_ms = round((agua_ret_m3h / 3600.0) / a_retorno, 2)

    # Topografía, fricción y transitorio
    tramo_km = p.distancia_total_km / 2.0
    dh_1 = p.cota_media_m - p.cota_ruta_m
    dh_2 = p.cota_pozo_m - p.cota_media_m
    dh_total = p.cota_pozo_m - p.cota_ruta_m

    f_fric = 0.021 * (1.0 + 3.1 * c_frac) * factor_temp
    dp_fric_bar = (
        f_fric * ((tramo_km * 1000.0) / d_envio) * (rho_slurry * (vel ** 2) / 2.0)
    ) / 100000.0

    dp_est_1 = (rho_slurry * 9.81 * dh_1) / 100000.0
    dp_est_2 = (rho_slurry * 9.81 * dh_2) / 100000.0

    c_onda_ms = 950.0
    dv_estimado = min(vel, 1.2)
    dp_joukowsky_bar = (rho_slurry * c_onda_ms * dv_estimado) / 100000.0
    ariete = round(dp_joukowsky_bar * 0.35, 2) if p.evento_ariete_activo else 0.0

    p1_bar = round(max(1.0, dp_fric_bar + dp_est_1 + 1.5 + ariete), 2)
    p2_bar = round(max(1.0, dp_fric_bar + dp_est_2 + 1.5 + ariete), 2)

    q_tot_m3s = q_pulpa_total_m3h / 3600.0
    kw_p1 = round(((p1_bar * 100000.0) * q_tot_m3s) / (1000.0 * 0.68), 1)
    kw_p2 = round(((p2_bar * 100000.0) * q_tot_m3s) / (1000.0 * 0.68), 1)

    dp_ret_bar = max(1.8, 2.2 + (densidad_agua_kg_m3 * 9.81 * max(0.0, -dh_total)) / 100000.0)
    kw_ret = round(((dp_ret_bar * 100000.0) * (agua_ret_m3h / 3600.0)) / (1000.0 * 0.75), 1)

    kw_bruta = round(kw_p1 + kw_p2 + kw_ret, 1)
    factor_sol = max(0.0, min(1.0, float(p.factor_radiacion_solar)))
    aporte_solar_kw = round(p.solar_fv_kwp * factor_sol, 1)
    kw_red_neta = round(max(0.0, kw_bruta - aporte_solar_kw), 1)
    ahorro_gravedad_kw = round(max(0.0, (-dh_total * rho_slurry * 9.81 * q_tot_m3s) / 1000.0), 1)
    kwh_por_ton = round(kw_red_neta / max(0.1, ton_total_th), 2)

    # Desgaste e impacto en ruta
    mat = MATERIALES_CURVA.get(p.material_curvas, MATERIALES_CURVA["goma"])
    factor_vel_conc = ((vel / 3.0) ** 2.6) * (conc / 15.0)
    abrasion = round(factor_vel_conc * 100.0 * mat["factor"], 1)
    vida_curvas_hs = int(mat["vida_base"] / max(0.15, factor_vel_conc * mat["factor"]))

    bal_inicio = round((cam_h * ton_por_batea) - ton_total_th, 1)
    bal_pozo = round(ton_total_th - p.demanda_blender_th, 1)

    camiones_evitados_dia = round(ton_dia / ton_por_batea, 0)
    km_evitados_dia = round(camiones_evitados_dia * km_ida_vuelta_batea, 1)
    co2_evitado_kg_dia = round(km_evitados_dia * 0.92, 0)

    alarmas = []
    estado = "OPTIMO"

    if vel < v_critica:
        alarmas.append(f"CRÍTICO — EMBANCAMIENTO: Velocidad ({vel} m/s) < crítica ({v_critica} m/s).")
        estado = "CRITICO"
    if niv_pozo < 15.0:
        alarmas.append(f"CRÍTICO — TOLVA POZO BAJA ({niv_pozo:.0f}%): Riesgo de corte al blender.")
        estado = "CRITICO"
    if p.calentamiento_solar_c < 8.0:
        alarmas.append(f"ALERTA TÉRMICA ({p.calentamiento_solar_c}°C): Alta viscosidad / congelamiento.")
        if estado == "OPTIMO":
            estado = "ALERTA"
    if p.evento_ariete_activo:
        alarmas.append(f"ALERTA — ARIETE (+{ariete} bar): Válvulas VA-01/02/03 aliviando onda.")
        if estado == "OPTIMO":
            estado = "ALERTA"
    if niv_pozo > 92.0:
        alarmas.append(f"ALERTA — TOLVA POZO ALTA ({niv_pozo:.0f}%): Modular o frenar bombeo.")
        if estado == "OPTIMO":
            estado = "ALERTA"
    if bal_pozo > 25 and not p.modo_auto_control:
        alarmas.append(f"ALERTA — EXCESO POZO (+{bal_pozo} t/h): Activar Auto-Control PLC.")
        if estado == "OPTIMO":
            estado = "ALERTA"
    elif bal_pozo < -15:
        alarmas.append(f"ALERTA — DÉFICIT POZO ({bal_pozo} t/h): No alcanza el caudal para el blender.")
        if estado == "OPTIMO":
            estado = "ALERTA"

    if not alarmas:
        alarmas.append(
            f"NORMAL — {accion_control} | Pulpa: {round(rho_slurry, 1)} kg/m³ | Tolva Pozo: {tolva_pozo_ton} t ({aut_real_pozo_min} min aut.) | Rep.: {round(agua_reposicion_m3h, 1)} m³/h."
        )

    return {
        "estado": estado,
        "es_rojo": estado == "CRITICO",
        "conductos_efectivos": conductos,
        "vel_efectiva": vel,
        "v_critica": v_critica,
        "conc_efectiva": conc,
        "conc_masica_pct": conc_masica_pct,
        "cam_efectivos": cam_h,
        "densidad_grano_kg_m3": round(densidad_grano_kg_m3, 1),
        "densidad_aparente_kg_m3": round(densidad_aparente_kg_m3, 1),
        "rho_slurry": round(rho_slurry, 1),
        "q_pulpa_total_m3h": round(q_pulpa_total_m3h, 1),
        "ton_total_th": round(ton_total_th, 1),
        "ton_dia": ton_dia,
        "tolva_ruta_ton": tolva_ruta_ton,
        "tolva_ruta_m3": tolva_ruta_m3,
        "tolva_media_ton": tolva_media_ton,
        "tolva_media_m3": tolva_media_m3,
        "tolva_pozo_ton": tolva_pozo_ton,
        "tolva_pozo_m3": tolva_pozo_m3,
        "nivel_tolva_ruta_pct": niv_ruta,
        "nivel_tolva_media_pct": niv_media,
        "nivel_tolva_pozo_pct": niv_pozo,
        "aut_real_ruta_min": aut_real_ruta_min,
        "aut_real_media_min": aut_real_media_min,
        "aut_real_pozo_min": aut_real_pozo_min,
        "agua_ret_m3h": round(agua_ret_m3h, 1),
        "agua_reposicion_m3h": round(agua_reposicion_m3h, 1),
        "vel_retorno_ms": vel_retorno_ms,
        "p1_bar": p1_bar,
        "p2_bar": p2_bar,
        "kw_p1": kw_p1,
        "kw_p2": kw_p2,
        "kw_ret": kw_ret,
        "kw_bruta": kw_bruta,
        "aporte_solar_kw": aporte_solar_kw,
        "kw_red_neta": kw_red_neta,
        "ahorro_gravedad_kw": ahorro_gravedad_kw,
        "kwh_por_ton": kwh_por_ton,
        "abrasion": abrasion,
        "vida_curvas_hs": vida_curvas_hs,
        "material_nombre": mat["nombre"],
        "bal_inicio": bal_inicio,
        "bal_pozo": bal_pozo,
        "camiones_evitados_dia": camiones_evitados_dia,
        "km_evitados_dia": km_evitados_dia,
        "co2_evitado_kg_dia": co2_evitado_kg_dia,
        "alarmas": alarmas,
    }
