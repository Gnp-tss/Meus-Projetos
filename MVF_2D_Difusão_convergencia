import numpy as np
import matplotlib.pyplot as plt
import scipy.sparse as sp
from scipy.sparse.linalg import spsolve
from scipy.interpolate import RegularGridInterpolator

# =====================================================================
# PARÂMETROS FÍSICOS
# =====================================================================
Lx, Ly = 0.5, 0.5      # comprimento e espessura da aleta [m]
k = 180.0              # condutividade [W/(m·°C)]
h = 85.0               # coeficiente de convecção [W/(m²·°C)]
Tinf = 25.0            # temperatura ambiente [°C]
Tb = 200.0             # temperatura da base (x = 0) [°C]


# =====================================================================
# SOLUÇÃO NUMÉRICA (MVF, malha centrada nas células)
#   - centro da célula (i, j): x = (j+0.5)dx , y = (i+0.5)dy
#   - base (x=0): Dirichlet, distância do centro à face = dx/2
#   - convecção nas faces: resistência em série (condução dx/2 + 1/h)
#     -> consistente e de 2ª ordem, sem "meia célula" improvisada
# =====================================================================
def resolver_mvf(nx, ny):
    dx, dy = Lx / nx, Ly / ny
    N = nx * ny
    idx = lambda i, j: i * nx + j

    # condutâncias [W/°C]
    GE = k * dy / dx                              # entre células vizinhas em x
    GN = k * dx / dy                              # entre células vizinhas em y
    G_base = k * dy / (dx / 2.0)                  # centro -> face da base (T = Tb)
    G_tip = dy / (dx / (2.0 * k) + 1.0 / h)       # centro -> ar (ponta)
    G_top = dx / (dy / (2.0 * k) + 1.0 / h)       # centro -> ar (topo/base da aleta)

    rows, cols, vals = [], [], []
    b = np.zeros(N)

    for i in range(ny):
        for j in range(nx):
            p = idx(i, j)
            aP = 0.0

            # vizinho oeste / base
            if j > 0:
                rows.append(p); cols.append(idx(i, j - 1)); vals.append(-GE); aP += GE
            else:
                aP += G_base; b[p] += G_base * Tb
            # vizinho leste / ponta (convecção)
            if j < nx - 1:
                rows.append(p); cols.append(idx(i, j + 1)); vals.append(-GE); aP += GE
            else:
                aP += G_tip; b[p] += G_tip * Tinf
            # vizinho sul / face inferior (convecção)
            if i > 0:
                rows.append(p); cols.append(idx(i - 1, j)); vals.append(-GN); aP += GN
            else:
                aP += G_top; b[p] += G_top * Tinf
            # vizinho norte / face superior (convecção)
            if i < ny - 1:
                rows.append(p); cols.append(idx(i + 1, j)); vals.append(-GN); aP += GN
            else:
                aP += G_top; b[p] += G_top * Tinf

            rows.append(p); cols.append(p); vals.append(aP)

    A = sp.csr_matrix((vals, (rows, cols)), shape=(N, N))
    T = spsolve(A.tocsc(), b).reshape(ny, nx)

    x = (np.arange(nx) + 0.5) * dx
    y = (np.arange(ny) + 0.5) * dy
    return x, y, T


def normas(erro):
    return np.max(np.abs(erro)), np.sqrt(np.mean(erro**2))


def ordem(erros, hs):
    return [np.log(erros[m] / erros[m + 1]) / np.log(hs[m] / hs[m + 1])
            for m in range(len(erros) - 1)]


# =====================================================================
# ESTUDO DE CONVERGÊNCIA: SOLUÇÃO DE REFERÊNCIA EM MALHA MUITO FINA (MVF vs. MVF)
#   - a malha fina é interpolada (cúbica) nos centros da malha grossa
# =====================================================================
malhas = [10, 20, 40, 80, 160]
hs = [Lx / n for n in malhas]
n_ref = 480
print(f"=== MVF vs. MVF de referência ({n_ref}x{n_ref}) ===")
x_ref, y_ref, T_ref = resolver_mvf(n_ref, n_ref)
interp = RegularGridInterpolator((y_ref, x_ref), T_ref, method="cubic")

err_linf_ref, err_l2_ref = [], []
solucoes = {}
for n in malhas:
    x, y, T = resolver_mvf(n, n)
    solucoes[n] = (x, y, T)
    Yg, Xg = np.meshgrid(y, x, indexing="ij")
    T_ref_grossa = interp(np.column_stack([Yg.ravel(), Xg.ravel()])).reshape(n, n)
    linf, l2 = normas(T - T_ref_grossa)
    err_linf_ref.append(linf)
    err_l2_ref.append(l2)
    print(f"{n:4d}x{n:<4d} dx = {Lx/n:.5f} m | L_inf = {linf:.5f} °C | L2 = {l2:.5f} °C")

p_ref = ordem(err_l2_ref, hs)
print("Ordem observada (L2):", ", ".join(f"{p:.2f}" for p in p_ref))

# =====================================================================
# GRÁFICOS
# =====================================================================
fig, axes = plt.subplots(1, 3, figsize=(17, 4.8))
hs_arr = np.array(hs)

# (a) Convergência log-log
ax = axes[0]
ax.loglog(hs_arr, err_l2_ref, 's-', label=f'L2 vs. Referência ({n_ref}²)')
ax.loglog(hs_arr, err_linf_ref, 'o-', label=f'L_inf vs. Referência ({n_ref}²)')
ax.loglog(hs_arr, err_l2_ref[0] * (hs_arr / hs_arr[0])**2, 'k--', label='Inclinação 2 (ideal)')
ax.set_xlabel('dx [m]'); ax.set_ylabel('Erro [°C]')
ax.set_title('Convergência de malha', fontweight='bold')
ax.grid(True, which='both', linestyle='--', alpha=0.5); ax.legend()

# (b) Perfil na linha central (malha 40x40 como exemplo)
n_ex = 40
x, y, T = resolver_mvf(n_ex, n_ex)
y_c = Ly / 2
x_fino = np.linspace(x_ref[0], x_ref[-1], 400)
T_ref_c = interp(np.column_stack([np.full_like(x_fino, y_c), x_fino]))
ax = axes[1]
ax.plot(x_fino, T_ref_c, 'k-', lw=2, label=f'MVF ref. {n_ref}²')
ax.plot(x, 0.5 * (T[n_ex // 2 - 1, :] + T[n_ex // 2, :]), 'ro', ms=4, label=f'MVF {n_ex}²')
ax.set_xlabel('x [m]'); ax.set_ylabel('T [°C]')
ax.set_title('Perfil na linha central (y = Ly/2)', fontweight='bold')
ax.grid(True, linestyle='--', alpha=0.6); ax.legend()

# (c) Mapa de erro da malha 40x40 vs. referência
Yg, Xg = np.meshgrid(y, x, indexing="ij")
T_ref_grossa = interp(np.column_stack([Yg.ravel(), Xg.ravel()])).reshape(n_ex, n_ex)
erro = np.abs(T - T_ref_grossa)
ax = axes[2]
cp = ax.contourf(Xg, Yg, erro, levels=40, cmap='viridis')
fig.colorbar(cp, ax=ax, label='Erro absoluto [°C]')
ax.set_xlabel('x [m]'); ax.set_ylabel('y [m]')
ax.set_title(f'Erro absoluto (malha {n_ex}², vs. referência)', fontweight='bold')

plt.tight_layout()
plt.savefig('convergencia_aleta.png', dpi=150)
plt.show()


# =====================================================================
# COMPARAÇÃO ENTRE AS MALHAS (gráfico de linhas)
# Temperatura ao longo do comprimento da aleta, na linha central (y = Ly/2)
# =====================================================================
def linha_central(x, y, T):
    n = len(y)
    return 0.5 * (T[n // 2 - 1, :] + T[n // 2, :])   # média das duas linhas vizinhas ao centro

x_fino = np.linspace(x_ref[0], x_ref[-1], 400)
T_ref_linha = interp(np.column_stack([np.full_like(x_fino, Ly / 2), x_fino]))

fig2, (axA, axB) = plt.subplots(1, 2, figsize=(14, 4.8))

axA.plot(x_fino, T_ref_linha, 'k-', lw=3, label=f'Referência {n_ref}x{n_ref}')
for n in malhas:
    x, y, T = solucoes[n]
    axA.plot(x, linha_central(x, y, T), 'o-', ms=3, lw=1, label=f'{n}x{n}')
axA.set_xlabel('Comprimento x (m)'); axA.set_ylabel('Temperatura (°C)')
axA.set_title('Temperatura na linha central: todas as malhas', fontweight='bold')
axA.grid(True, linestyle='--', alpha=0.6); axA.legend()

for n in malhas:
    x, y, T = solucoes[n]
    ref_nos_pontos = interp(np.column_stack([np.full_like(x, Ly / 2), x]))
    axB.plot(x, linha_central(x, y, T) - ref_nos_pontos, 'o-', ms=3, lw=1, label=f'{n}x{n}')
axB.axhline(0, color='k', lw=1)
axB.set_xlabel('Comprimento x (m)'); axB.set_ylabel('T(malha) - T(referência) (°C)')
axB.set_title('Diferença para a referência (zoom no erro)', fontweight='bold')
axB.grid(True, linestyle='--', alpha=0.6); axB.legend()

plt.tight_layout()
plt.savefig('comparacao_malhas.png', dpi=150)
plt.show()
