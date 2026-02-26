import React, { useState, useEffect, useCallback, useMemo } from 'react';
import { Loader2, Sparkles, Database, Activity, ExternalLink, Droplets, Tag } from 'lucide-react';

const App = () => {
  // 1. 修復亂跳問題：直接在這裡設定初始值為 amethyst，拔除 useEffect 內的強制切換
  const [activeTab, setActiveTab] = useState('amethyst');
  const [isScanning, setIsScanning] = useState(true);
  const [images, setImages] = useState({}); 
  const [loadingStates, setLoadingStates] = useState({});

  // 2. 加入 fallback 備案圖片，確保 AI 失敗時「絕對不黑屏」
  const cocktailData = useMemo(() => ({
    'citrine': { 
      id: "C-01", name: "黃水晶", eng: "Citrine", color: "#fbbf24", 
      meaning: "顯化與豐盛之石。點燃意志力，吸引財富與正向能量。",
      ingredients: ["綠茶琴酒", "蘭姆酒", "黃色水果", "果汁牛奶", "通寧水"],
      stats: { abv: "8.0%", price: "350", sour: 40, sweet: 80, body: 30 },
      ig: "https://www.instagram.com/p/DPQ7wjkiaSK/",
      prompt: "Golden citrine crystal, honey transparency, black background, high quality photography.",
      fallback: "https://images.unsplash.com/photo-1615114814213-a245ffc79e9a?auto=format&fit=crop&w=800&q=80"
    },
    'amethyst': { 
      id: "A-02", name: "紫水晶", eng: "Amethyst", color: "#a855f7", 
      meaning: "智慧與平靜之石。提升直覺，平撫焦慮，達成身心靈的平衡冥想。",
      ingredients: ["白蘭地", "威士忌", "早餐茶", "藍莓", "桑椹酒", "山楂"],
      stats: { abv: "10.0%", price: "400", sour: 50, sweet: 50, body: 50 },
      ig: "https://www.instagram.com/p/DPQ85MiiWy0/",
      prompt: "Purple amethyst crystal cluster, sharp facets, deep violet, black background, studio light.",
      fallback: "https://images.unsplash.com/photo-1566907722747-d16ed41b52bc?auto=format&fit=crop&w=800&q=80"
    },
    'clear-quartz': { 
      id: "Q-03", name: "白水晶", eng: "Clear Quartz", color: "#f8fafc", 
      meaning: "能量淨化之王。極致乾淨且純粹，放大感官直覺，清理思緒雜質。",
      ingredients: ["六琴酒 (Roku Gin)", "櫻花", "紫蘇", "不甜苦艾酒 (Dry Vermouth)"],
      stats: { abv: "25.0%", price: "350", sour: 15, sweet: 10, body: 95 },
      ig: "https://www.instagram.com/p/DPQ9SSSCYfd/",
      prompt: "Clear quartz crystal point, transparent glass-like texture, black background, sharp focus.",
      fallback: "https://images.unsplash.com/photo-1587652990090-67c742c382ce?auto=format&fit=crop&w=800&q=80"
    },
    'fluorite': { 
      id: "F-04", name: "綠螢石", eng: "Green Fluorite", color: "#4ade80", 
      meaning: "學習與專注之石。四季春基底融合石蓮花與芭樂，平衡心輪。",
      ingredients: ["四季春龍舌蘭", "石蓮花", "芭樂", "酪梨牛奶"],
      stats: { abv: "8.0%", price: "380", sour: 70, sweet: 35, body: 55 },
      ig: "https://www.instagram.com/p/DPQ948wCSmY/",
      prompt: "Green fluorite crystal, translucent emerald green, mineral specimen, black background.",
      fallback: "https://images.unsplash.com/photo-1596401057633-54a8fe8ef647?auto=format&fit=crop&w=800&q=80"
    },
    'rose-quartz': { 
      id: "R-05", name: "粉晶石", eng: "Rose Quartz", color: "#f472b6", 
      meaning: "無條件之愛。吸引良緣，修復內心創傷，散發柔和魅力。",
      ingredients: ["琴酒", "草莓", "覆盆莓", "紫蘇"],
      stats: { abv: "10.0%", price: "350", sour: 40, sweet: 80, body: 35 },
      ig: "https://www.instagram.com/p/DPQ9f4GCU9w/",
      prompt: "Pink rose quartz, soft pink color, translucent milky texture, black background.",
      fallback: "https://images.unsplash.com/photo-1564823126868-b80c10b71946?auto=format&fit=crop&w=800&q=80"
    },
    'sunstone': { 
      id: "S-06", name: "太陽石", eng: "Sunstone", color: "#f97316", 
      meaning: "陽光與自信之石。奶油與木瓜牛奶的濃郁結合，驅散憂慮。",
      ingredients: ["奶油威士忌", "榛果", "龍眼", "柳橙", "木瓜牛奶泡沫"],
      stats: { abv: "12.0%", price: "400", sour: 50, sweet: 80, body: 60 },
      ig: "https://www.instagram.com/p/DPQ7kP5iePz/",
      prompt: "Orange sunstone crystal, sparkling inclusions, warm glow, black background.",
      fallback: "https://images.unsplash.com/photo-1600861194942-f883de0dfe96?auto=format&fit=crop&w=800&q=80"
    },
    'smoky-quartz': { 
      id: "M-07", name: "茶晶", eng: "Smoky Quartz", color: "#78350f", 
      meaning: "接地與保護之石。層次豐富的焙煎氣息，轉化為穩定的力量。",
      ingredients: ["奶油威士忌", "黑糖龍眼", "黑巧克力", "烏龍焙茶奶", "咖啡"],
      stats: { abv: "15.0%", price: "400", sour: 10, sweet: 40, body: 90 },
      ig: "https://www.instagram.com/p/DPQ9sf6ieZz/",
      prompt: "Dark smoky quartz crystal, translucent brown, raw mineral, black background.",
      fallback: "https://images.unsplash.com/photo-1598442082260-2e4d021c33ea?auto=format&fit=crop&w=800&q=80"
    }
  }), []);

  // 穩定的圖片載入邏輯
  const fetchCrystalImage = useCallback(async (key) => {
    if (images[key] || loadingStates[key]) return;

    setLoadingStates(prev => ({ ...prev, [key]: true }));

    const apiKey = ""; 
    const url = `https://generativelanguage.googleapis.com/v1beta/models/imagen-4.0-generate-001:predict?key=${apiKey}`;
    const targetCrystal = cocktailData[key];

    try {
      const response = await fetch(url, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          instances: { prompt: targetCrystal.prompt },
          parameters: { sampleCount: 1 }
        })
      });
      
      if (!response.ok) throw new Error('API Request Failed');
      
      const result = await response.json();
      const base64 = result.predictions?.[0]?.bytesBase64Encoded;
      
      if (base64) {
        setImages(prev => ({ ...prev, [key]: `data:image/png;base64,${base64}` }));
      } else {
        throw new Error('Image empty');
      }
    } catch (err) {
      // 3. AI 載入失敗時，不再顯示錯誤畫面，而是「瞬間」套用備案高畫質圖庫
      console.log(`[Bar entry] AI generation failed for ${key}, using high-quality fallback.`);
      setImages(prev => ({ ...prev, [key]: targetCrystal.fallback }));
    } finally {
      setLoadingStates(prev => ({ ...prev, [key]: false }));
    }
  }, [images, loadingStates, cocktailData]);

  useEffect(() => {
    // 4. 大幅縮短開場動畫時間 (從 2000 降至 1200ms)
    const scanTimer = setTimeout(() => setIsScanning(false), 1200);
    
    // 預先載入紫水晶
    fetchCrystalImage('amethyst');

    // 延遲背景預先載入其他水晶，讓主執行緒保持順暢
    const preloadTimer = setTimeout(() => {
      Object.keys(cocktailData).forEach((key, index) => {
        if (key !== 'amethyst') {
          setTimeout(() => fetchCrystalImage(key), index * 800);
        }
      });
    }, 2000);

    return () => {
      clearTimeout(scanTimer);
      clearTimeout(preloadTimer);
    };
  }, [cocktailData, fetchCrystalImage]);

  const current = cocktailData[activeTab];
  const currentImg = images[activeTab];

  // 5. 全新設計的超質感 Bar entry 開場載入畫面
  if (isScanning) {
    return (
      <div className="h-screen flex flex-col items-center justify-center bg-[#050505] relative overflow-hidden">
        {/* 背景微光 */}
        <div className="absolute inset-0 bg-gradient-to-b from-purple-900/10 to-transparent"></div>
        
        <div className="z-10 flex flex-col items-center">
          <h1 className="text-4xl md:text-6xl font-serif tracking-[0.3em] text-white/90 mb-4 animate-[fadeIn_0.5s_ease-out]">
            Bar entry
          </h1>
          <div className="w-12 h-[1px] bg-white/30 mb-8 animate-[pulse_1s_ease-in-out_infinite]"></div>
          
          <div className="flex items-center gap-4 text-stone-500">
            <Loader2 size={16} className="animate-spin text-stone-400" />
            <p className="text-[10px] tracking-[0.8em] uppercase font-bold">Archive Syncing</p>
          </div>
        </div>
      </div>
    );
  }

  return (
    <div className="min-h-screen pb-40 bg-[#050505] text-[#d6d3d1] font-sans selection:bg-white/10 animate-[fadeIn_0.5s_ease-out]">
      <header className="fixed top-0 w-full z-50 bg-[#050505]/90 backdrop-blur-xl px-8 py-6 flex justify-between items-center border-b border-white/5">
        <div className="flex items-center gap-4">
          <div className="w-1.5 h-1.5 rounded-full animate-pulse" style={{ backgroundColor: current.color, boxShadow: `0 0 8px ${current.color}` }}></div>
          <span className="text-[12px] tracking-[0.5em] uppercase font-black text-white/90">Bar Entry</span>
        </div>
        <div className="text-[9px] font-mono text-stone-600 tracking-widest">NO. {current.id}</div>
      </header>

      <main className="max-w-md mx-auto pt-32 px-6">
        {/* 水晶展示區塊 */}
        <div className="relative aspect-square mb-12 flex items-center justify-center bg-[#080808] border border-white/5 rounded-3xl overflow-hidden shadow-[0_30px_60px_rgba(0,0,0,0.6)] group">
          <div className="absolute inset-0 opacity-15 blur-[80px] transition-colors duration-1000" style={{ backgroundColor: current.color }}></div>
          
          {loadingStates[activeTab] && !currentImg ? (
            <div className="flex flex-col items-center gap-4 z-10">
              <Loader2 size={24} className="animate-spin text-stone-600" />
              <span className="text-[9px] text-stone-600 tracking-widest uppercase">Fetching Material</span>
            </div>
          ) : (
            <img 
              src={currentImg} 
              className="w-full h-full object-cover sm:max-w-[85%] sm:max-h-[85%] sm:object-contain animate-[float_12s_ease-in-out_infinite] z-10 drop-shadow-[0_10px_30px_rgba(0,0,0,0.8)] transition-opacity duration-700" 
              alt={current.name}
            />
          )}
        </div>

        {/* 標題與連結 */}
        <div className="text-center mb-10">
          <h1 className="text-5xl font-serif font-extralight text-white mb-3 tracking-wide transition-colors duration-500">{current.name}</h1>
          <p className="text-[11px] text-stone-500 tracking-[0.6em] uppercase font-bold mb-8">{current.eng}</p>
          <a href={current.ig} target="_blank" rel="noopener noreferrer" className="inline-flex items-center gap-3 px-10 py-3.5 border border-white/10 rounded-full text-[10px] tracking-widest uppercase font-bold text-stone-400 hover:text-white hover:bg-white/5 hover:border-white/30 transition-all duration-300">
            <ExternalLink size={12} /> View Archive
          </a>
        </div>

        {/* 資訊卡片區 */}
        <div className="space-y-6">
          <section className="bg-white/[0.02] p-8 border border-white/5 border-l-2 rounded-r-2xl transition-colors duration-500" style={{ borderLeftColor: current.color }}>
            <div className="flex items-center gap-2 text-stone-600 mb-4">
              <Sparkles size={14} />
              <span className="text-[9px] uppercase tracking-widest font-black">Resonance</span>
            </div>
            <p className="text-[15px] text-stone-300 leading-relaxed font-light italic">{current.meaning}</p>
          </section>

          <div className="grid grid-cols-2 gap-4">
            <div className="bg-white/[0.02] p-6 border border-white/5 rounded-2xl">
              <div className="flex items-center justify-center gap-2 text-stone-600 mb-2">
                <Droplets size={12} />
                <span className="text-[9px] uppercase tracking-widest font-black">酒精濃度</span>
              </div>
              <p className="text-2xl text-stone-100 text-center font-light">{current.stats.abv}</p>
            </div>
            <div className="bg-white/[0.02] p-6 border border-white/5 rounded-2xl">
              <div className="flex items-center justify-center gap-2 text-stone-600 mb-2">
                <Tag size={12} />
                <span className="text-[9px] uppercase tracking-widest font-black">單杯定價</span>
              </div>
              <p className="text-2xl text-stone-100 text-center font-mono">NT${current.stats.price}</p>
            </div>
          </div>

          <section className="bg-white/[0.02] p-8 border border-white/5 rounded-2xl">
            <div className="flex items-center gap-2 text-stone-600 mb-6">
              <Database size={14} />
              <span className="text-[9px] uppercase tracking-widest font-black">Ingredients</span>
            </div>
            <div className="space-y-4">
              {current.ingredients?.map((ing, i) => (
                <div key={i} className="flex items-center gap-4 text-[14px] text-stone-400 font-light">
                  <div className="w-1.5 h-1.5 rounded-full opacity-50 transition-colors duration-500 shadow-[0_0_5px_currentColor]" style={{ backgroundColor: current.color, color: current.color }}></div>
                  {ing}
                </div>
              ))}
            </div>
          </section>

          <section className="bg-white/[0.02] p-8 border border-white/5 rounded-2xl">
            <div className="flex items-center gap-2 text-stone-600 mb-8">
              <Activity size={14} />
              <span className="text-[9px] uppercase tracking-widest font-black">Sensory</span>
            </div>
            {[
              { label: '酸度 Sour', val: current.stats.sour },
              { label: '甜度 Sweet', val: current.stats.sweet },
              { label: '酒感 Body', val: current.stats.body }
            ].map(s => (
              <div key={s.label} className="mb-8 last:mb-0">
                <div className="flex justify-between text-[9px] text-stone-500 uppercase tracking-[0.2em] font-bold mb-3">
                  <span>{s.label}</span>
                  <span className="opacity-40">{s.val}%</span>
                </div>
                <div className="h-[2px] bg-white/5 w-full overflow-hidden rounded-full">
                  <div 
                    className="h-full transition-all duration-1000 ease-out" 
                    style={{ width: `${s.val}%`, backgroundColor: current.color, boxShadow: `0 0 10px ${current.color}` }}
                  ></div>
                </div>
              </div>
            ))}
          </section>
        </div>
      </main>

      {/* 底部導覽列 */}
      <nav className="fixed bottom-0 w-full bg-[#050505]/95 backdrop-blur-2xl border-t border-white/5 py-6 overflow-x-auto scrollbar-hide z-50">
        <div className="flex justify-start sm:justify-center gap-8 px-6 min-w-max pb-2">
          {Object.keys(cocktailData).map(key => (
            <button 
              key={key} 
              onClick={() => setActiveTab(key)} 
              className={`flex flex-col items-center gap-2 transition-all duration-500 ${activeTab === key ? 'opacity-100 scale-110' : 'opacity-30 hover:opacity-60 grayscale hover:grayscale-0'}`}
            >
              <div className="w-1.5 h-1.5 rounded-full transition-all duration-300" style={{ backgroundColor: cocktailData[key].color, boxShadow: activeTab === key ? `0 0 8px ${cocktailData[key].color}` : 'none' }}></div>
              <span className="text-[10px] font-bold tracking-tighter uppercase whitespace-nowrap">{cocktailData[key].name}</span>
            </button>
          ))}
        </div>
      </nav>

      <style dangerouslySetInnerHTML={{__html: `
        @keyframes float { 
          0%, 100% { transform: translateY(0) rotate(0); } 
          50% { transform: translateY(-12px) rotate(1deg); } 
        }
        @keyframes fadeIn {
          from { opacity: 0; }
          to { opacity: 1; }
        }
        .scrollbar-hide::-webkit-scrollbar { display: none; }
        .scrollbar-hide { -ms-overflow-style: none; scrollbar-width: none; }
      `}} />
    </div>
  );
};

export default App;
