<template>
  <div class="min-h-screen bg-white text-slate-600 font-sans selection:bg-[#00c572]/20">
    <Head>
      <Title>CAR ANGEL — Seu anjo da guarda automotivo</Title>
      <Meta name="description" content="Simplificando a manutenção do seu veículo para evitar dores de cabeça e gastos inesperados." />
      <Link rel="preconnect" href="https://fonts.googleapis.com" />
      <Link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="" />
      <Link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;500;600;700;800&family=Inter:wght@400;500;600&display=swap" rel="stylesheet" />
    </Head>

    <CarangelHeader />

    <main class="overflow-hidden">
      <!-- HERO SECTION -->
      <section id="inicio" class="relative pt-32 pb-20 lg:pt-48 lg:pb-32 bg-slate-50">
        <!-- Abstract Background Glows -->
        <div class="absolute top-[-10%] right-[-5%] w-[500px] h-[500px] bg-[#00c572]/10 rounded-full blur-[120px] pointer-events-none" />
        <div class="absolute top-[20%] left-[-10%] w-[600px] h-[600px] bg-[#00b0ff]/5 rounded-full blur-[150px] pointer-events-none" />
        
        <!-- Grid pattern -->
        <div class="absolute inset-0 bg-[url('data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNDAiIGhlaWdodD0iNDAiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+PGNpcmNsZSBjeD0iMSIgY3k9IjEiIHI9IjEiIGZpbGw9InJnYmEoMCwwLDAsMC4wNSkiLz48L3N2Zz4=')] z-0" />

        <div class="max-w-7xl mx-auto px-6 relative z-10">
          <div class="flex flex-col items-center text-center max-w-4xl mx-auto animate-fade-up">
            <div class="inline-flex items-center gap-2 px-4 py-2 rounded-full bg-white border border-slate-200 text-sm font-semibold text-slate-700 mb-8 shadow-sm">
              <span class="w-2 h-2 rounded-full bg-[#00c572] animate-pulse" />
              Versão 2.0 já disponível
            </div>
            
            <h1 style="font-family: 'Plus Jakarta Sans', sans-serif;" class="text-5xl md:text-7xl font-extrabold text-slate-900 leading-tight mb-6 tracking-tight">
              Seu <span class="text-transparent bg-clip-text bg-gradient-to-r from-[#00c572] to-[#00b0ff]">anjo da guarda</span> automotivo
            </h1>
            
            <p class="text-lg md:text-xl text-slate-600 font-medium mb-10 max-w-2xl leading-relaxed" style="font-family: 'Inter', sans-serif;">
              Simplificando a manutenção do seu veículo para evitar dores de cabeça e gastos inesperados. Controle total na palma da sua mão.
            </p>
            
            <div class="flex flex-col sm:flex-row items-center gap-4 mb-12">
              <a href="#download" class="w-full sm:w-auto inline-flex justify-center items-center gap-2 bg-[#00c572] hover:bg-[#00a860] text-white font-bold px-8 py-4 rounded-xl transition-all duration-300 shadow-[0_4px_20px_rgba(0,197,114,0.3)] hover:shadow-[0_8px_30px_rgba(0,197,114,0.4)] hover:-translate-y-1">
                Baixe Grátis Agora
              </a>
              <a href="#como-funciona" class="w-full sm:w-auto inline-flex justify-center items-center gap-2 bg-white hover:bg-slate-50 text-slate-700 font-semibold px-8 py-4 rounded-xl transition-all duration-300 border border-slate-200 shadow-sm hover:shadow-md">
                Saiba Mais
              </a>
            </div>
            
            <div class="flex items-center gap-6 opacity-60">
              <p class="text-xs font-semibold uppercase tracking-wider text-slate-800">Disponível em</p>
              <div class="flex gap-4 text-slate-800">
                <!-- Apple icon placeholder -->
                <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24"><path d="M17.05 20.28c-.98.95-2.05.88-3.08.4-1.09-.5-2.08-.48-3.24 0-1.44.62-2.2.44-3.06-.35C2.79 15.25 3.51 7.59 9.05 7.31c1.35.07 2.29.74 3.08.78 1.18-.19 2.31-.88 3.5-.84 1.54.06 2.75.64 3.49 1.69-2.91 1.77-2.4 5.37.49 6.54-.7 1.83-1.63 3.65-2.56 4.8zM12.03 7.25c-.15-2.23 1.66-4.07 3.74-4.25.29 2.58-2.34 4.5-3.74 4.25z"/></svg>
                <!-- Play icon placeholder -->
                <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24"><path d="M5 21.34L19.5 12 5 2.66v18.68zm2-14.4l8.36 5.06L7 17.06V6.94z"/></svg>
              </div>
            </div>
          </div>

          <!-- Abstract Dashboard Mockup -->
          <div class="mt-20 relative mx-auto max-w-5xl rounded-2xl overflow-hidden border border-slate-200 shadow-[0_20px_50px_rgba(0,0,0,0.1)] bg-white animate-fade-in aspect-video">
            <!-- Header bar -->
            <div class="h-12 border-b border-slate-100 flex items-center px-4 gap-2 bg-slate-50">
              <div class="w-3 h-3 rounded-full bg-red-400" />
              <div class="w-3 h-3 rounded-full bg-amber-400" />
              <div class="w-3 h-3 rounded-full bg-emerald-400" />
            </div>
            <!-- Mock Content -->
            <div class="p-8 grid grid-cols-1 md:grid-cols-3 gap-6 h-full">
              <!-- Sidebar/Stats -->
              <div class="col-span-1 flex flex-col gap-4">
                <div class="h-32 bg-slate-50 rounded-xl border border-slate-100 flex flex-col justify-center p-6 shadow-sm">
                  <p class="text-slate-500 text-sm mb-2 font-medium">Saúde do Veículo</p>
                  <p class="text-[#00c572] text-4xl font-bold">98%</p>
                </div>
                <div class="flex-1 bg-slate-50 rounded-xl border border-slate-100 p-6 shadow-sm">
                  <div class="w-full h-4 bg-slate-200 rounded-full mb-4" />
                  <div class="w-2/3 h-4 bg-slate-200 rounded-full mb-4" />
                  <div class="w-4/5 h-4 bg-slate-200 rounded-full" />
                </div>
              </div>
              <!-- Main Chart -->
              <div class="col-span-2 bg-slate-50 rounded-xl border border-slate-100 p-6 relative overflow-hidden shadow-sm">
                <p class="text-slate-500 text-sm mb-6 font-medium">Próximas Manutenções</p>
                <div class="flex flex-col gap-4">
                  <div class="flex items-center gap-4 bg-white p-4 rounded-xl border border-[#00c572]/30 shadow-sm">
                    <div class="w-10 h-10 rounded-full bg-[#00c572]/10 flex items-center justify-center text-[#00c572]">
                      <svg class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19.428 15.428a2 2 0 00-1.022-.547l-2.387-.477a6 6 0 00-3.86.517l-.318.158a6 6 0 01-3.86.517L6.05 15.21a2 2 0 00-1.806.547M8 4h8l-1 1v5.172a2 2 0 00.586 1.414l5 5c1.26 1.26.367 3.414-1.415 3.414H4.828c-1.782 0-2.674-2.154-1.414-3.414l5-5A2 2 0 009 10.172V5L8 4z" /></svg>
                    </div>
                    <div class="flex-1">
                      <p class="text-slate-900 font-semibold">Troca de Óleo</p>
                      <p class="text-xs text-slate-500 font-medium">Faltam 500km</p>
                    </div>
                  </div>
                  <div class="flex items-center gap-4 bg-white p-4 rounded-xl border border-slate-100 shadow-sm">
                    <div class="w-10 h-10 rounded-full bg-slate-100 flex items-center justify-center text-slate-400">
                      <svg class="w-5 h-5" fill="none" viewBox="0 0 24 24" stroke="currentColor"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z" /><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" /></svg>
                    </div>
                    <div class="flex-1">
                      <p class="text-slate-900 font-semibold">Revisão de Freios</p>
                      <p class="text-xs text-slate-500 font-medium">Em 2 meses</p>
                    </div>
                  </div>
                </div>
                <div class="absolute bottom-0 left-0 w-full h-32 bg-gradient-to-t from-slate-50 to-transparent pointer-events-none" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- BENEFÍCIOS -->
      <section id="beneficios" class="py-24 relative bg-white border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-6">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 style="font-family: 'Plus Jakarta Sans', sans-serif;" class="text-3xl md:text-5xl font-extrabold text-slate-900 mb-6 tracking-tight">
              Por que escolher o <span class="text-[#00c572]">CAR ANGEL</span>?
            </h2>
          </div>
          
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
            <div v-for="(ben, idx) in beneficios" :key="idx" class="bg-slate-50 border border-slate-100 p-8 rounded-2xl hover:bg-white hover:shadow-xl hover:border-[#00c572]/30 transition-all duration-300 group">
              <div class="w-14 h-14 bg-white border border-slate-100 shadow-sm rounded-xl flex items-center justify-center text-[#00c572] mb-6 group-hover:scale-110 transition-transform" v-html="ben.icon">
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">{{ ben.title }}</h3>
              <p class="text-sm text-slate-600 leading-relaxed font-medium">{{ ben.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- FUNCIONALIDADES -->
      <section id="funcionalidades" class="py-24 bg-slate-50 relative border-b border-slate-100">
        <div class="max-w-7xl mx-auto px-6">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 style="font-family: 'Plus Jakarta Sans', sans-serif;" class="text-3xl md:text-5xl font-extrabold text-slate-900 mb-6 tracking-tight">
              Funcionalidades que <span class="text-[#00b0ff]">Transformam</span> sua Experiência
            </h2>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(func, idx) in funcionalidades" :key="idx" class="relative p-8 rounded-2xl bg-white border border-slate-200 shadow-sm hover:shadow-xl hover:border-[#00c572]/30 overflow-hidden group transition-all duration-300">
              <!-- Glow on hover -->
              <div class="absolute top-0 right-0 w-32 h-32 bg-[#00c572]/5 rounded-full blur-[50px] opacity-0 group-hover:opacity-100 transition-opacity duration-500" />
              
              <div class="text-[#00c572] w-8 h-8 mb-4" v-html="func.icon"></div>
              <h3 class="text-lg font-bold text-slate-900 mb-3">{{ func.title }}</h3>
              <p class="text-sm text-slate-600 leading-relaxed font-medium">{{ func.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- COMO FUNCIONA -->
      <section id="como-funciona" class="py-32 relative bg-white">
        <div class="absolute right-0 top-1/2 -translate-y-1/2 w-1/3 h-[600px] bg-[#00c572]/5 blur-[150px] pointer-events-none" />
        
        <div class="max-w-7xl mx-auto px-6">
          <div class="mb-20">
            <h2 style="font-family: 'Plus Jakarta Sans', sans-serif;" class="text-3xl md:text-5xl font-extrabold text-slate-900 mb-6 tracking-tight">
              Como o CAR ANGEL <span class="text-[#00c572]">simplifica</span> sua vida
            </h2>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-4 gap-8 relative">
            <!-- Connecting Line (Desktop) -->
            <div class="hidden md:block absolute top-10 left-[12.5%] right-[12.5%] h-[2px] bg-gradient-to-r from-transparent via-[#00c572]/30 to-transparent" />

            <div v-for="(step, idx) in steps" :key="idx" class="relative z-10 flex flex-col items-start md:items-center md:text-center gap-6">
              <div class="w-20 h-20 bg-white border-2 border-[#00c572]/30 rounded-full flex items-center justify-center text-2xl font-black text-[#00c572] shadow-[0_4px_20px_rgba(0,197,114,0.15)] bg-clip-padding relative">
                <div class="absolute inset-2 bg-slate-50 rounded-full -z-10" />
                {{ idx + 1 }}
              </div>
              <div>
                <h3 class="text-xl font-bold text-slate-900 mb-3">{{ step.title }}</h3>
                <p class="text-sm text-slate-600 leading-relaxed font-medium">{{ step.desc }}</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- DEPOIMENTOS -->
      <section id="depoimentos" class="py-24 bg-slate-50 border-y border-slate-100">
        <div class="max-w-7xl mx-auto px-6">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 style="font-family: 'Plus Jakarta Sans', sans-serif;" class="text-3xl md:text-5xl font-extrabold text-slate-900 mb-6 tracking-tight">
              O que dizem nossos <span class="text-[#00b0ff]">usuários</span>
            </h2>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
            <div v-for="(dep, idx) in depoimentos" :key="idx" class="bg-white border border-slate-200 shadow-sm hover:shadow-xl p-8 rounded-2xl flex flex-col h-full transition-shadow duration-300">
              <div class="flex items-center gap-2 mb-6">
                <span class="text-[#00c572]">★</span><span class="text-[#00c572]">★</span><span class="text-[#00c572]">★</span><span class="text-[#00c572]">★</span><span class="text-[#00c572]">★</span>
              </div>
              <p class="text-slate-700 font-medium leading-relaxed mb-8 flex-1">
                "{{ dep.texto }}"
              </p>
              <div class="flex items-center gap-4 pt-6 border-t border-slate-100">
                <div class="w-10 h-10 bg-slate-100 rounded-full flex items-center justify-center text-slate-900 font-bold border border-slate-200">
                  {{ dep.nome.charAt(0) }}
                </div>
                <div>
                  <p class="text-slate-900 font-bold text-sm">{{ dep.nome }}</p>
                  <p class="text-slate-500 text-xs font-medium">{{ dep.local }}</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- CTA FINAL -->
      <section id="download" class="py-32 relative overflow-hidden bg-white">
        <div class="absolute inset-0 bg-[#00c572] mix-blend-multiply opacity-[0.02]" />
        <div class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-full max-w-4xl h-[400px] bg-gradient-to-r from-[#00c572]/10 to-[#00b0ff]/10 blur-[100px] pointer-events-none rounded-full" />
        
        <div class="max-w-4xl mx-auto px-6 text-center relative z-10">
          <h2 style="font-family: 'Plus Jakarta Sans', sans-serif;" class="text-4xl md:text-6xl font-extrabold text-slate-900 mb-6 tracking-tight">
            Seu veículo merece um <span class="text-transparent bg-clip-text bg-gradient-to-r from-[#00c572] to-[#00b0ff]">anjo da guarda.</span><br />
            Você merece tranquilidade.
          </h2>
          <p class="text-lg text-slate-600 font-medium mb-10 max-w-2xl mx-auto">
            Junte-se a milhares de motoristas inteligentes que transformaram a forma de cuidar de seus veículos.
          </p>
          
          <button class="bg-[#00c572] hover:bg-[#00a860] text-white font-bold px-10 py-5 rounded-2xl text-lg transition-all duration-300 shadow-[0_8px_30px_rgba(0,197,114,0.3)] hover:shadow-[0_12px_40px_rgba(0,197,114,0.4)] hover:-translate-y-1">
            BAIXE AGORA GRATUITAMENTE
          </button>
          <p class="text-sm text-slate-500 mt-6 font-semibold">Disponível para iOS e Android • Instalação rápida</p>
        </div>
      </section>

      <CarangelFooter />
    </main>
  </div>
</template>

<script setup lang="ts">
const beneficios = [
  { icon: '<svg fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-6 h-6"><path stroke-linecap="round" stroke-linejoin="round" d="M9 12.75L11.25 15 15 9.75m-3-7.036A11.959 11.959 0 013.598 6 11.99 11.99 0 003 9.749c0 5.592 3.824 10.29 9 11.623 5.176-1.332 9-6.03 9-11.622 0-1.31-.21-2.571-.598-3.751h-.152c-3.196 0-6.1-1.248-8.25-3.285z" /></svg>', title: 'Prevenção de Problemas', desc: 'Antecipe-se a problemas mecânicos com alertas preventivos. Monitoramos os prazos recomendados e avisamos na hora de agir.' },
  { icon: '<svg fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-6 h-6"><path stroke-linecap="round" stroke-linejoin="round" d="M12 6v12m-3-2.818l.879.659c1.171.879 3.07.879 4.242 0 1.172-.879 1.172-2.303 0-3.182C13.536 12.219 12.768 12 12 12c-.725 0-1.45-.22-2.003-.659-1.106-.879-1.106-2.303 0-3.182s2.9-.879 4.006 0l.415.33M21 12a9 9 0 11-18 0 9 9 0 0118 0z" /></svg>', title: 'Economia Real', desc: 'Economize dinheiro com manutenção preventiva. Veículos bem mantidos duram mais e consomem menos combustível.' },
  { icon: '<svg fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-6 h-6"><path stroke-linecap="round" stroke-linejoin="round" d="M3.75 12h16.5m-16.5 3.75h16.5M3.75 19.5h16.5M5.625 4.5h12.75a1.875 1.875 0 010 3.75H5.625a1.875 1.875 0 010-3.75z" /></svg>', title: 'Organização Total', desc: 'Todos os dados organizados em um só lugar. Esqueça pastas cheias de notas fiscais e anotações.' },
  { icon: '<svg fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-6 h-6"><path stroke-linecap="round" stroke-linejoin="round" d="M9 12.75L11.25 15 15 9.75M21 12a9 9 0 11-18 0 9 9 0 0118 0z" /></svg>', title: 'Segurança em 1º Lugar', desc: 'Dirija com tranquilidade. O app ajuda a garantir que itens críticos de segurança estejam sempre em dia.' },
]

const funcionalidades = [
  { icon: '<svg fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-full h-full"><path stroke-linecap="round" stroke-linejoin="round" d="M15.666 3.888A2.25 2.25 0 0013.5 2.25h-3c-1.03 0-1.9.693-2.166 1.638m7.332 0c.055.194.084.4.084.612v0a.75.75 0 01-.75.75H9a.75.75 0 01-.75-.75v0c0-.212.03-.418.084-.612m7.332 0c.646.049 1.288.11 1.927.184 1.1.128 1.907 1.077 1.907 2.185V19.5a2.25 2.25 0 01-2.25 2.25H6.75A2.25 2.25 0 014.5 19.5V6.257c0-1.108.806-2.057 1.907-2.185a48.208 48.208 0 011.927-.184M12 12.75h.008v.008H12v-.008zM12 15h.008v.008H12V15zM12 17.25h.008v.008H12v-.008zM9.75 15h.008v.008H9.75V15zM9.75 17.25h.008v.008H9.75v-.008zM7.5 15h.008v.008H7.5V15zM7.5 17.25h.008v.008H7.5v-.008zm6.75-2.25h.008v.008h-.008v-.008zm0 2.25h.008v.008h-.008V15zm0 2.25h.008v.008h-.008v-.008z" /></svg>', title: 'Checklist Personalizado', desc: 'Crie checklists para diferentes situações. Viagem longa, dia a dia ou inspeção completa.' },
  { icon: '<svg fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-full h-full"><path stroke-linecap="round" stroke-linejoin="round" d="M14.857 17.082a23.848 23.848 0 005.454-1.31A8.967 8.967 0 0118 9.75v-.7V9A6 6 0 006 9v.75a8.967 8.967 0 01-2.312 6.022c1.733.64 3.56 1.085 5.455 1.31m5.714 0a24.255 24.255 0 01-5.714 0m5.714 0a3 3 0 11-5.714 0" /></svg>', title: 'Lembretes Inteligentes', desc: 'Receba alertas baseados em KM ou tempo. Aprendemos com seus hábitos de direção.' },
  { icon: '<svg fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-full h-full"><path stroke-linecap="round" stroke-linejoin="round" d="M12 6v6h4.5m4.5 0a9 9 0 11-18 0 9 9 0 0118 0z" /></svg>', title: 'Histórico Completo', desc: 'Registre cada serviço, troca de peça e abastecimento com extrema facilidade.' },
  { icon: '<svg fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-full h-full"><path stroke-linecap="round" stroke-linejoin="round" d="M11.42 15.17L17.25 21A2.652 2.652 0 0021 17.25l-5.877-5.877M11.42 15.17l2.496-3.03c.317-.384.74-.626 1.208-.766M11.42 15.17l-4.655 5.653a2.548 2.548 0 11-3.586-3.586l6.837-5.63m5.108-.233c.55-.164 1.163-.188 1.743-.14a4.5 4.5 0 004.486-6.336l-3.276 3.277a3.004 3.004 0 01-2.25-2.25l3.276-3.276a4.5 4.5 0 00-6.336 4.486c.091 1.076-.071 2.264-.904 2.95l-.102.085m-1.745 1.437L5.909 7.5H4.5L2.25 3.75l1.5-1.5L7.5 4.5v1.409l4.26 4.26m-1.745 1.437l1.745-1.437m6.615 8.206L15.75 15.75M4.867 19.125h.008v.008h-.008v-.008z" /></svg>', title: 'Diagnóstico Simplificado', desc: 'Entenda os problemas em linguagem simples. Traduzimos termos técnicos e códigos de erro.' },
  { icon: '<svg fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-full h-full"><path stroke-linecap="round" stroke-linejoin="round" d="M3 13.125C3 12.504 3.504 12 4.125 12h2.25c.621 0 1.125.504 1.125 1.125v6.75C7.5 20.496 6.996 21 6.375 21h-2.25A1.125 1.125 0 013 19.875v-6.75zM9.75 8.625c0-.621.504-1.125 1.125-1.125h2.25c.621 0 1.125.504 1.125 1.125v11.25c0 .621-.504 1.125-1.125 1.125h-2.25a1.125 1.125 0 01-1.125-1.125V8.625zM16.5 4.125c0-.621.504-1.125 1.125-1.125h2.25C20.496 3 21 3.504 21 4.125v15.75c0 .621-.504 1.125-1.125 1.125h-2.25a1.125 1.125 0 01-1.125-1.125V4.125z" /></svg>', title: 'Gastos Controlados', desc: 'Acompanhe e analise gastos através de gráficos intuitivos: combustível, manutenção e reparos.' },
  { icon: '<svg fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-full h-full"><path stroke-linecap="round" stroke-linejoin="round" d="M19.5 14.25v-2.625a3.375 3.375 0 00-3.375-3.375h-1.5A1.125 1.125 0 0113.5 7.125v-1.5a3.375 3.375 0 00-3.375-3.375H8.25m0 12.75h7.5m-7.5 3H12M10.5 2.25H5.625c-.621 0-1.125.504-1.125 1.125v17.25c0 .621.504 1.125 1.125 1.125h12.75c.621 0 1.125-.504 1.125-1.125V11.25a9 9 0 00-9-9z" /></svg>', title: 'Relatórios Detalhados', desc: 'Exporte relatórios completos para seguro, venda do veículo ou controle financeiro pessoal.' },
]

const steps = [
  { title: 'Cadastre seu veículo', desc: 'Adicione as informações básicas como marca, modelo, ano e quilometragem atual.' },
  { title: 'Configure lembretes', desc: 'Escolha quais manutenções monitorar e defina a frequência por tempo ou KM.' },
  { title: 'Receba alertas', desc: 'Enviaremos notificações quando alguma manutenção estiver se aproximando.' },
  { title: 'Mantenha em dia', desc: 'O CAR ANGEL cria um perfil completo do seu veículo, exibindo todo o histórico.' },
]

const depoimentos = [
  { nome: 'Maria L.', local: 'São Paulo', texto: 'Desde que comecei a usar o CAR ANGEL, nunca mais esqueci uma troca de óleo ou filtro. O aplicativo é muito intuitivo e me ajuda a manter meu carro sempre em ordem, sem complicações.' },
  { nome: 'Carlos R.', local: 'Brasília', texto: 'Como motorista de aplicativo, preciso manter meu carro impecável. O CAR ANGEL me ajuda a controlar gastos e programar manutenções sem interferir na minha agenda de trabalho.' },
  { nome: 'Juliana M.', local: 'Porto Alegre', texto: 'Sempre fui negligente com a manutenção do meu carro até ter um problema sério. Com o CAR ANGEL, agora mantenho tudo em dia e já economizei muito dinheiro.' },
]
</script>

<style>
/* Smooth scroll behavior */
html {
  scroll-behavior: smooth;
}
</style>
