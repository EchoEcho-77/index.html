<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>三维干旱识别与Copula风险评估平台</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; background-color: #f8f9fa; }
        .hero-bg { background: linear-gradient(90deg, #1e3a8a 0%, #3b82f6 100%); color: white; }
        .card { background: white; border-radius: 8px; box-shadow: 0 4px 6px rgba(0,0,0,0.1); padding: 20px; margin-bottom: 20px; }
        h2 { color: #1e3a8a; border-bottom: 2px solid #e5e7eb; padding-bottom: 10px; margin-bottom: 15px; font-weight: bold; }
        .latex { font-family: 'Times New Roman', serif; font-style: italic; background: #f3f4f6; padding: 2px 5px; border-radius: 4px; }
    </style>
</head>
<body>

    <nav class="bg-gray-800 text-white p-4 sticky top-0 z-50">
        <div class="container mx-auto flex justify-between items-center">
            <h1 class="text-xl font-bold">3D-Drought & Copula Lab</h1>
            <div class="space-x-4">
                <a href="#framework" class="hover:text-blue-300">研究框架</a>
                <a href="#methodology" class="hover:text-blue-300">核心方法</a>
                <a href="#references" class="hover:text-blue-300">参考文献</a>
                <a href="#frontier" class="hover:text-blue-300">前沿趋势</a>
            </div>
        </div>
    </nav>

    <header class="hero-bg py-20 text-center">
        <h1 class="text-4xl font-bold mb-4">基于游程理论与Copula的三维干旱识别体系</h1>
        <p class="text-xl opacity-90">Spatio-Temporal Drought Identification & Probabilistic Risk Assessment</p>
    </header>

    <div class="container mx-auto py-10 px-4">

        <section id="framework" class="mb-12">
            <div class="card">
                <h2 class="text-2xl">1. 研究框架 (Research Framework)</h2>
                <div class="grid grid-cols-1 md:grid-cols-3 gap-6 text-center">
                    <div class="p-4 border rounded bg-blue-50">
                        <div class="font-bold text-lg mb-2">① 数据输入</div>
                        <p class="text-sm text-gray-600">格点降水/气温数据<br>SPI/SPEI 指数计算</p>
                    </div>
                    <div class="p-4 border rounded bg-blue-100">
                        <div class="font-bold text-lg mb-2">② 三维识别 (Core)</div>
                        <p class="text-sm text-gray-600">游程理论 (Run Theory)<br>时空连通域聚类 (3D Clustering)</p>
                    </div>
                    <div class="p-4 border rounded bg-blue-50">
                        <div class="font-bold text-lg mb-2">③ 风险评估</div>
                        <p class="text-sm text-gray-600">Copula 联合概率建模<br>重现期分析</p>
                    </div>
                </div>
            </div>
        </section>

        <section id="methodology" class="mb-12">
            <div class="card">
                <h2 class="text-2xl">2. 核心方法 (Methodology)</h2>
                
                <h3 class="font-bold text-lg mt-4">A. 改进的游程理论</h3>
                <p class="mb-4 text-gray-700">结合时空维度，定义干旱事件为连续的三维时空体（Voxel Structure）。判定标准包括：</p>
                <ul class="list-disc ml-6 mb-4 text-gray-700">
                    <li><span class="font-semibold">阈值:</span> SPEI < -1.0</li>
                    <li><span class="font-semibold">空间连接:</span> 相邻格点连接</li>
                    <li><span class="font-semibold">时间重叠:</span> $O_t = A_t \cap A_{t+1} > 0$</li>
                </ul>

                <h3 class="font-bold text-lg mt-4">B. Copula 函数构建</h3>
                <p class="mb-2 text-gray-700">利用 Sklar 定理构建多变量联合分布：</p>
                <div class="bg-gray-100 p-4 rounded text-center my-2">
                    $F(d, s) = C(F_D(d), F_S(s); \theta)$
                </div>
                <p class="text-sm text-gray-500">其中 $d$ 为干旱历时，$s$ 为干旱强度，$\theta$ 为Copula参数。</p>
            </div>
        </section>

        <section id="references" class="mb-12">
            <div class="card">
                <h2 class="text-2xl">3. 核心参考文献库 (References)</h2>
                <div class="overflow-x-auto">
                    <table class="min-w-full text-sm text-left text-gray-500">
                        <thead class="text-xs text-gray-700 uppercase bg-gray-50">
                            <tr>
                                <th class="px-6 py-3">分类</th>
                                <th class="px-6 py-3">引用信息</th>
                                <th class="px-6 py-3">关键点</th>
                            </tr>
                        </thead>
                        <tbody>
                            <tr class="bg-white border-b">
                                <td class="px-6 py-4 font-medium text-gray-900">理论基础</td>
                                <td class="px-6 py-4">Yevjevich, V. (1967). <i>An Objective Approach to Definitions...</i></td>
                                <td class="px-6 py-4">游程理论奠基</td>
                            </tr>
                            <tr class="bg-white border-b">
                                <td class="px-6 py-4 font-medium text-gray-900">Copula应用</td>
                                <td class="px-6 py-4">Shiau, J. T. (2006). <i>Fitting Drought Duration and Severity...</i></td>
                                <td class="px-6 py-4">双变量Copula经典</td>
                            </tr>
                            <tr class="bg-white border-b">
                                <td class="px-6 py-4 font-medium text-gray-900">三维识别</td>
                                <td class="px-6 py-4">Xu, K., et al. (2015). <i>A new method for spatiotemporal drought...</i></td>
                                <td class="px-6 py-4">3D聚类算法详解</td>
                            </tr>
                             <tr class="bg-white border-b">
                                <td class="px-6 py-4 font-medium text-gray-900">综合前沿</td>
                                <td class="px-6 py-4">Liu, Y., et al. (2019). <i>Probabilistic assessment... using 3D clustering and copulas.</i></td>
                                <td class="px-6 py-4">3D+Copula结合</td>
                            </tr>
                        </tbody>
                    </table>
                </div>
            </div>
        </section>

        <section id="frontier" class="mb-12">
            <div class="card">
                <h2 class="text-2xl">4. 前沿研究趋势 (Frontier)</h2>
                <ul class="list-disc ml-6 space-y-2 text-gray-700">
                    <li><strong>动态轨迹追踪:</strong> 分析干旱质心的移动路径与大气环流（如西风带）的关系。</li>
                    <li><strong>多维复合风险:</strong> 研究“高温-干旱”或“干旱-野火”的复合时空结构。</li>
                    <li><strong>机器学习融合:</strong> 利用 CNN/LSTM 预测三维干旱体的演变趋势。</li>
                </ul>
            </div>
        </section>

    </div>

    <footer class="bg-gray-800 text-white text-center py-6">
        <p>&copy; 2024 Drought Research Lab. Generated by AI Assistant.</p>
    </footer>

</body>
</html>
