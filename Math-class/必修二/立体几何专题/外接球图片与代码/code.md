ok

```python

import numpy as np  
import matplotlib.pyplot as plt  
from mpl_toolkits.mplot3d import Axes3D  
from mpl_toolkits.mplot3d.art3d import Poly3DCollection  
  
# Set style  
plt.rcParams["font.sans-serif"] = [  
    "LXGW WenKai",  
    "Noto Sans CJK SC",  
    "WenQuanYi Zen Hei",  
    "WenQuanYi Micro Hei",  
]  
plt.rcParams["mathtext.fontset"] = "cm"  
plt.rcParams["axes.unicode_minus"] = False  
  
  
def draw_tetrahedron():  
    # 1. Math Modeling  
    P = np.array([0, 0, 0])  
    a, b, c = 4, 3, 5  
    A = np.array([a, 0, 0])  
    B = np.array([0, b, 0])  
    C = np.array([0, 0, c])  
  
    fig = plt.figure(figsize=(14, 10), facecolor="#F8F9FA")  
    gs = fig.add_gridspec(2, 2, hspace=0.3, wspace=0.2)  
  
    # Faces definition  
    face_abc = [A, B, C]  
    face_pab = [P, A, B]  
    face_pbc = [P, B, C]  
    face_pca = [P, C, A]  
  
    def setup_ax(ax, title):  
        ax.set_facecolor("#F8F9FA")  
        ax.set_title(title, fontsize=14, pad=10)  
        if isinstance(ax, Axes3D):  
            ax.xaxis.pane.fill = False  
            ax.yaxis.pane.fill = False  
            ax.zaxis.pane.fill = False  
            ax.xaxis.pane.set_edgecolor('none')  
            ax.yaxis.pane.set_edgecolor('none')  
            ax.zaxis.pane.set_edgecolor('none')  
            ax.grid(False)  
            ax.set_xticks([])  
            ax.set_yticks([])  
            ax.set_zticks([])  
        else:  
            ax.set_aspect('equal')  
            ax.axis('off')  
  
    # --- Perspective View ---  
    ax1 = fig.add_subplot(gs[0, 0], projection='3d')  
    setup_ax(ax1, "透视视图 (Perspective)")  
  
    poly_abc = Poly3DCollection([face_abc], alpha=0.3, facecolor='#1865F2', edgecolor='#1865F2', lw=2)  
    ax1.add_collection3d(poly_abc)  
    poly_lat = Poly3DCollection([face_pab, face_pbc, face_pca], alpha=0.1, facecolor='#CCCCCC', edgecolor='none')  
    ax1.add_collection3d(poly_lat)  
  
    edges_abc = [[A, B], [B, C], [C, A]]  
    for edge in edges_abc:  
        ax1.plot([edge[0][0], edge[1][0]], [edge[0][1], edge[1][1]], [edge[0][2], edge[1][2]], color='#1865F2', lw=2)  
    for edge in [[P, A], [P, B], [P, C]]:  
        ax1.plot([edge[0][0], edge[1][0]], [edge[0][1], edge[1][1]], [edge[0][2], edge[1][2]], color='#21242C', lw=1.5)  
  
    ax1.text(P[0] - 0.4, P[1] - 0.4, P[2] - 0.4, r"$P$", fontsize=12)  
    ax1.text(A[0] + 0.2, A[1], A[2], r"$A$", fontsize=12)  
    ax1.text(B[0], B[1] + 0.3, B[2], r"$B$", fontsize=12)  
    ax1.text(C[0], C[1], C[2] + 0.3, r"$C$", fontsize=12)  
    ax1.view_init(elev=25, azim=40)  
    ax1.set_xlim(-1, 5);  
    ax1.set_ylim(-1, 5);  
    ax1.set_zlim(-1, 5)  
  
    # --- Top View (xy plane) ---  
    ax2 = fig.add_subplot(gs[0, 1])  
    setup_ax(ax2, "俯视图 (Top View - $xy$ 面)")  
    ax2.fill([P[0], A[0], B[0]], [P[1], A[1], B[1]], color='#CCCCCC', alpha=0.2)  
    ax2.plot([P[0], A[0]], [P[1], A[1]], color='#21242C', lw=2)  
    ax2.plot([P[0], B[0]], [P[1], B[1]], color='#21242C', lw=2)  
    ax2.plot([A[0], B[0]], [A[1], B[1]], color='#1865F2', lw=2)  
    ax2.text(P[0] - 0.3, P[1] - 0.3, r"$P(C)$", fontsize=12)  
    ax2.text(A[0] + 0.1, A[1], r"$A$", fontsize=12)  
    ax2.text(B[0], B[1] + 0.1, r"$B$", fontsize=12)  
    ax2.text(a / 2, -0.4, r"$a$", color='#D92916')  
    ax2.text(-0.4, b / 2, r"$b$", color='#D92916')  
  
    # --- Front View (xz plane) ---  
    ax3 = fig.add_subplot(gs[1, 0])  
    setup_ax(ax3, "正视图 (Front View - $xz$ 面)")  
    ax3.fill([P[0], A[0], C[0]], [P[2], A[2], C[2]], color='#CCCCCC', alpha=0.2)  
    ax3.plot([P[0], A[0]], [P[2], A[2]], color='#21242C', lw=2)  
    ax3.plot([P[0], C[0]], [P[2], C[2]], color='#21242C', lw=2)  
    ax3.plot([A[0], C[0]], [A[2], C[2]], color='#1865F2', lw=2)  
    ax3.text(P[0] - 0.3, P[2] - 0.3, r"$P(B)$", fontsize=12)  
    ax3.text(A[0] + 0.1, A[2], r"$A$", fontsize=12)  
    ax3.text(C[0], C[2] + 0.1, r"$C$", fontsize=12)  
    ax3.text(a / 2, -0.4, r"$a$", color='#D92916')  
    ax3.text(-0.4, c / 2, r"$c$", color='#D92916')  
  
    # --- Side View (yz plane) ---  
    ax4 = fig.add_subplot(gs[1, 1])  
    setup_ax(ax4, "侧视图 (Side View - $yz$ 面)")  
    ax4.fill([P[1], B[1], C[1]], [P[2], B[2], C[2]], color='#CCCCCC', alpha=0.2)  
    ax4.plot([P[1], B[1]], [P[2], B[2]], color='#21242C', lw=2)  
    ax4.plot([P[1], C[1]], [P[2], C[2]], color='#21242C', lw=2)  
    ax4.plot([B[1], C[1]], [B[2], C[2]], color='#1865F2', lw=2)  
    ax4.text(P[1] - 0.3, P[2] - 0.3, r"$P(A)$", fontsize=12)  
    ax4.text(B[1] + 0.1, B[2], r"$B$", fontsize=12)  
    ax4.text(C[1], C[2] + 0.1, r"$C$", fontsize=12)  
    ax4.text(b / 2, -0.4, r"$b$", color='#D92916')  
    ax4.text(-0.4, c / 2, r"$c$", color='#D92916')  
  
    plt.suptitle("三棱锥 $P-ABC$ 多视角展示 (墙角模型)", fontsize=20, y=0.98)  
    plt.savefig("tetrahedron_pabc_multi.png", dpi=300, bbox_inches='tight')  
    plt.show()  
  
  
if __name__ == "__main__":  
    draw_tetrahedron()


```


------

good

```python
import matplotlib.pyplot as plt  
import numpy as np  
from mpl_toolkits.mplot3d.art3d import Poly3DCollection  
import matplotlib.patheffects as PathEffects  
  
# ==================== 1. 全局配置 ====================plt.rcParams['font.sans-serif'] = ['SimHei', 'Songti SC', 'Arial Unicode MS']  
plt.rcParams['axes.unicode_minus'] = False  
  
# 几何参数  
a, b, c = 4.0, 3.5, 5.0  
  
# 核心顶点  
P = np.array([0, 0, 0])  
A = np.array([a, 0, 0])  
B = np.array([0, b, 0])  
C = np.array([0, 0, c])  
  
# 计算长方体中心和外接球半径  
center = np.array([a / 2, b / 2, c / 2])  
R = 0.5 * np.sqrt(a ** 2 + b ** 2 + c ** 2)  
  
  
# ==================== 2. 核心绘图函数 ====================def draw_step(ax, step):  
    # --- A. 绘制核心三棱锥 (保持最初的优雅质感) ---  
    faces = [  
        [P, A, B],  # 底面  
        [P, B, C],  # 侧面1  
        [P, C, A],  # 侧面2  
        [A, B, C]  # 截面斜面  
    ]  
    face_colors = ['#EAEDED', '#EAEDED', '#EAEDED', '#85C1E9']  
    face_alphas = [0.8, 0.8, 0.8, 0.4]  # 截面设为半透明玻璃质感  
  
    for i in range(4):  
        poly = Poly3DCollection([faces[i]], facecolors=face_colors[i],  
                                edgecolors='none', alpha=face_alphas[i])  
        ax.add_collection3d(poly)  
  
    # 粗体直角棱  
    ax.plot([0, a], [0, 0], [0, 0], color='#2C3E50', linewidth=2.5, zorder=4)  
    ax.plot([0, 0], [0, b], [0, 0], color='#2C3E50', linewidth=2.5, zorder=4)  
    ax.plot([0, 0], [0, 0], [0, c], color='#2C3E50', linewidth=2.5, zorder=4)  
    # 截面边框  
    ax.plot([a, 0, 0, a], [0, b, 0, 0], [0, 0, c, 0], color='#2B70F5', linewidth=1.5, zorder=4)  
  
    # 打点与文字标记  
    ax.scatter(*zip(P, A, B, C), color='white', edgecolor='#2C3E50', s=30, zorder=5)  
  
    def add_text(pt, text, color='black'):  
        txt = ax.text(pt[0], pt[1], pt[2], text, fontsize=12, color=color,  
                      style='italic', ha='center', va='center', zorder=6)  
        txt.set_path_effects([PathEffects.withStroke(linewidth=3, foreground='white')])  
  
    add_text(P + [-0.5, -0.5, -0.5], 'P')  
    add_text(A + [0.5, 0, 0], 'A')  
    add_text(B + [0, 0.5, 0], 'B')  
    add_text(C + [0, 0, 0.5], 'C')  
  
    # --- B. 步骤 2 & 3: 绘制补全的长方体 ---    if step >= 2:  
        # 补全的8个顶点中剩下的4个  
        V1, V2, V3, V4 = [a, b, 0], [a, 0, c], [0, b, c], [a, b, c]  
        lines = [  
            (A, V1), (B, V1), (A, V2), (C, V2),  
            (B, V3), (C, V3), (V1, V4), (V2, V4), (V3, V4)  
        ]  
        for p1, p2 in lines:  
            ax.plot([p1[0], p2[0]], [p1[1], p2[1]], [p1[2], p2[2]],  
                    color='#7F8C8D', linestyle='--', linewidth=1.2, zorder=1)  
  
        # 标记中心点 O        ax.scatter(*center, color='red', s=40, zorder=6)  
        add_text(center + [0, 0, 0.6], 'O (球心)', color='red')  
        # 画一条体对角线 P -> V4 穿过 O        ax.plot([0, a], [0, b], [0, c], color='red', linestyle='-.', linewidth=1, alpha=0.5)  
  
    # --- C. 步骤 3: 绘制完美外接球 ---    if step >= 3:  
        # 高分辨率球面网格 (设为极淡的蓝色，去除杂乱网格线)  
        u, v = np.mgrid[0:2 * np.pi:50j, 0:np.pi:30j]  
        xs = center[0] + R * np.cos(u) * np.sin(v)  
        ys = center[1] + R * np.sin(u) * np.sin(v)  
        zs = center[2] + R * np.cos(v)  
        ax.plot_surface(xs, ys, zs, color='#AED6F1', alpha=0.1,  
                        edgecolor='none', shade=True, zorder=0)  
  
        # 绘制球体的三个维度的“赤道/大圆”，增加几何立体感  
        theta = np.linspace(0, 2 * np.pi, 100)  
        ax.plot(center[0] + R * np.cos(theta), center[1] + R * np.sin(theta), center[2],  
                color='#3498DB', linewidth=1, alpha=0.3, zorder=2)  
        ax.plot(center[0] + R * np.cos(theta), center[1], center[2] + R * np.sin(theta),  
                color='#3498DB', linewidth=1, alpha=0.3, zorder=2)  
        ax.plot(center[0], center[1] + R * np.cos(theta), center[2] + R * np.sin(theta),  
                color='#3498DB', linewidth=1, alpha=0.3, zorder=2)  
  
    # --- D. 锁定 3D 绝对比例 (彻底防止球体畸形) ---  
    max_limit = R * 1.2  
    ax.set_xlim([center[0] - max_limit, center[0] + max_limit])  
    ax.set_ylim([center[1] - max_limit, center[1] + max_limit])  
    ax.set_zlim([center[2] - max_limit, center[2] + max_limit])  
    ax.set_box_aspect([1, 1, 1])  # 强制长宽高 1:1:1  
    ax.view_init(elev=20, azim=35)  
    ax.set_axis_off()  
  
  
# ==================== 3. 页面布局与渲染 ====================fig = plt.figure(figsize=(18, 6), facecolor='white')  
fig.suptitle("墙角三棱锥的外接球构建过程", fontsize=20, y=0.95, color='#333333')  
  
titles = [  
    "第一步：原三棱锥 $P-ABC$\n（三条侧棱两两垂直）",  
    "第二步：以 $PA, PB, PC$ 为棱补成长方体\n（长方体对角线即外接球直径）",  
    "第三步：绘制外接球\n（球心位于长方体中心，半径 $R=\\frac{1}{2}\\sqrt{a^2+b^2+c^2}$）"  
]  
  
for i in range(3):  
    ax = fig.add_subplot(1, 3, i + 1, projection='3d')  
    draw_step(ax, step=i + 1)  
    ax.set_title(titles[i], fontsize=14, y=0.98, color='#555555', linespacing=1.5)  
  
plt.tight_layout()  
plt.subplots_adjust(top=0.85)  
  
# 保存与展示  
save_path = "Pyramid_to_Sphere.png"  
plt.savefig(save_path, dpi=300, bbox_inches='tight')  
print(f"图像已保存为: {save_path}")  
plt.show()
```