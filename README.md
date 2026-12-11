<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0" />
  <title>Ordem de Serviço em Campo | Confluence Field App</title>
  <!-- Tailwind CSS via CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Fonte Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet" />
  <style>
    /* Configurações base e prevenção de zoom automático no iOS (font-size >= 16px) */
    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
      background-color: #f4f5f7;
      color: #172b4d;
      -webkit-tap-highlight-color: transparent;
    }

    input, select, textarea {
      font-size: 16px !important;
    }

    /* Área de assinatura sem scroll acidental durante o toque */
    .signature-pad-container {
      touch-action: none;
      user-select: none;
      -webkit-user-select: none;
    }

    /* Estilos específicos para impressão / salvar como PDF */
    @media print {
      body {
        background-color: #ffffff !important;
        padding: 0 !important;
      }
      .no-print {
        display: none !important;
      }
      #receipt-view {
        box-shadow: none !important;
        border: none !important;
        margin: 0 !important;
        padding: 0 !important;
        max-width: 100% !important;
      }
    }
  </style>
</head>
<body class="min-h-screen pb-10">

  <!-- Barra superior estilo Atlassian / Confluence -->
  <header class="no-print sticky top-0 z-30 bg-[#0052CC] text-white shadow-md">
    <div class="max-w-lg mx-auto px-4 py-3 flex items-center justify-between">
      <div class="flex items-center gap-2.5">
        <!-- Ícone Confluence / Field Service SVG -->
        <div class="w-9 h-9 rounded-lg bg-white/15 flex items-center justify-center shrink-0">
          <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2m-6 9l2 2 4-4" />
          </svg>
        </div>
        <div>
          <h1 class="text-base font-bold leading-tight">Atendimento em Campo</h1>
          <p class="text-xs text-blue-100 leading-tight">Registro de Ordem de Serviço</p>
        </div>
      </div>
      <span id="header-badge" class="text-xs font-semibold bg-white/20 px-2.5 py-1 rounded-full">
        Em preenchimento
      </span>
    </div>
  </header>

  <!-- Notificação Flutuante (substitui alert()) -->
  <div id="toast-container" class="no-print fixed bottom-4 left-4 right-4 z-50 flex flex-col items-center pointer-events-none"></div>

  <!-- Container Principal -->
  <main class="max-w-lg mx-auto px-3 sm:px-4 pt-4">

    <!-- =========================================================
         VISÃO 1: FORMULÁRIO DE PREENCHIMENTO EM CAMPO
         ========================================================= -->
    <div id="form-view" class="space-y-4">

      <!-- 1. Bloco de Orientações da Atividade em Campo -->
      <section class="bg-white rounded-xl border border-[#DFE1E6] shadow-sm overflow-hidden">
        <div class="bg-[#DEEBFF] px-4 py-3 flex items-center justify-between gap-2 border-b border-blue-200/70">
          <button
            type="button"
            id="btn-toggle-guide"
            class="flex items-center gap-2 text-left flex-1 min-h-[44px] focus:outline-none"
            aria-expanded="true"
          >
            <svg class="w-5 h-5 text-[#0052CC] shrink-0" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
            </svg>
            <span class="font-bold text-sm text-[#0747A6]">Orientações da Atividade em Campo</span>
            <svg id="guide-chevron" class="w-4 h-4 text-[#0747A6] transition-transform duration-200 ml-auto shrink-0" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
            </svg>
          </button>

          <button
            type="button"
            id="btn-edit-guide"
            class="min-h-[44px] px-3 rounded-lg bg-white/80 hover:bg-white text-[#0052CC] text-xs font-semibold border border-blue-200 flex items-center gap-1.5 shrink-0 transition"
            title="Editar roteiro de orientação"
          >
            <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M15.232 5.232l3.536 3.536m-2.036-5.036a2.5 2.5 0 113.536 3.536L6.5 21.036H3v-3.572L16.732 3.732z" />
            </svg>
            <span id="btn-edit-guide-label">Editar</span>
          </button>
        </div>

        <!-- Corpo expansível das orientações -->
        <div id="guide-body" class="p-4 bg-[#F8FAFC]">
          <!-- Modo Leitura -->
          <div id="guide-read-mode" class="text-sm text-[#172B4D] leading-relaxed whitespace-pre-line"></div>

          <!-- Modo Edição (Gestor) -->
          <div id="guide-edit-mode" class="hidden space-y-2.5">
            <label for="guide-textarea" class="block text-xs font-semibold text-[#42526E]">
              Ajuste o roteiro de instruções para o técnico em campo:
            </label>
            <textarea
              id="guide-textarea"
              rows="5"
              class="w-full rounded-lg border border-[#C1C7D0] p-3 text-sm text-[#172B4D] bg-white focus:border-[#0052CC] focus:ring-2 focus:ring-blue-200 outline-none"
            ></textarea>
            <div class="flex gap-2">
              <button
                type="button"
                id="btn-save-guide"
                class="flex-1 min-h-[44px] bg-[#0052CC] hover:bg-[#0747A6] text-white font-semibold text-sm rounded-lg transition"
              >
                Salvar Roteiro
              </button>
              <button
                type="button"
                id="btn-reset-guide"
                class="min-h-[44px] px-3 bg-[#EBECF0] hover:bg-[#DFE1E6] text-[#42526E] font-semibold text-xs rounded-lg transition"
              >
                Restaurar Padrão
              </button>
            </div>
          </div>
        </div>
      </section>

      <!-- 2. Dados do Atendimento -->
      <section class="bg-white rounded-xl border border-[#DFE1E6] shadow-sm p-4 space-y-4">
        <h2 class="text-sm font-bold uppercase tracking-wider text-[#5E6C84] border-b border-[#EBECF0] pb-2">
          1. Identificação do Atendimento
        </h2>

        <div>
          <label for="tech-name" class="block text-sm font-semibold text-[#172B4D] mb-1.5">
            Nome do Técnico <span class="text-[#DE350B]">*</span>
          </label>
          <input
            id="tech-name"
            type="text"
            autocomplete="name"
            placeholder="Ex.: Carlos Eduardo Silva"
            class="w-full min-h-[46px] px-3.5 rounded-lg border border-[#C1C7D0] bg-[#FAFBFC] focus:bg-white focus:border-[#0052CC] focus:ring-2 focus:ring-blue-100 outline-none transition"
          />
        </div>

        <div>
          <label for="client-location" class="block text-sm font-semibold text-[#172B4D] mb-1.5">
            Cliente / Local de Atendimento <span class="text-[#DE350B]">*</span>
          </label>
          <input
            id="client-location"
            type="text"
            placeholder="Ex.: Unidade Centro - Sala Técnica 02"
            class="w-full min-h-[46px] px-3.5 rounded-lg border border-[#C1C7D0] bg-[#FAFBFC] focus:bg-white focus:border-[#0052CC] focus:ring-2 focus:ring-blue-100 outline-none transition"
          />
        </div>

        <div>
          <label for="equipment-serial" class="block text-sm font-semibold text-[#172B4D] mb-1.5">
            Identificação / Nº de Série do Equipamento <span class="text-[#DE350B]">*</span>
          </label>
          <input
            id="equipment-serial"
            type="text"
            placeholder="Ex.: INV-8842 / SN: BR2026-991"
            class="w-full min-h-[46px] px-3.5 rounded-lg border border-[#C1C7D0] bg-[#FAFBFC] focus:bg-white focus:border-[#0052CC] focus:ring-2 focus:ring-blue-100 outline-none transition"
          />
        </div>

        <!-- Status do Atendimento (Botões grandes fáceis de tocar) -->
        <div>
          <span class="block text-sm font-semibold text-[#172B4D] mb-1.5">
            Status do Atendimento <span class="text-[#DE350B]">*</span>
          </span>
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-2" role="radiogroup" aria-label="Status do atendimento">
            <button
              type="button"
              data-status="Concluído"
              class="status-btn min-h-[46px] px-3 rounded-lg border-2 font-semibold text-sm flex items-center justify-center gap-2 transition border-[#00875A] bg-[#E3FCEF] text-[#006644]"
            >
              <span class="w-2.5 h-2.5 rounded-full bg-[#00875A]"></span>
              Concluído
            </button>
            <button
              type="button"
              data-status="Pendente de peça"
              class="status-btn min-h-[46px] px-3 rounded-lg border-2 font-semibold text-sm flex items-center justify-center gap-2 transition border-[#DFE1E6] bg-[#FAFBFC] text-[#42526E]"
            >
              <span class="w-2.5 h-2.5 rounded-full bg-[#FF991F]"></span>
              Pendente de peça
            </button>
            <button
              type="button"
              data-status="Reagendar"
              class="status-btn min-h-[46px] px-3 rounded-lg border-2 font-semibold text-sm flex items-center justify-center gap-2 transition border-[#DFE1E6] bg-[#FAFBFC] text-[#42526E]"
            >
              <span class="w-2.5 h-2.5 rounded-full bg-[#DE350B]"></span>
              Reagendar
            </button>
          </div>
          <input type="hidden" id="attendance-status" value="Concluído" />
        </div>

        <!-- Campo Condicional (aparece quando Status != Concluído) -->
        <div
          id="conditional-pending-box"
          class="hidden p-3.5 rounded-lg bg-[#FFFAE6] border border-[#FFE380] space-y-2 transition-all"
        >
          <label for="pending-reason" class="block text-sm font-bold text-[#974F0C]">
            Peça necessária ou motivo do reagendamento <span class="text-[#DE350B]">*</span>
          </label>
          <textarea
            id="pending-reason"
            rows="2"
            placeholder="Informe o código/nome da peça pendente ou a justificativa para nova visita..."
            class="w-full p-3 rounded-lg border border-[#FFAB00] bg-white focus:border-[#0052CC] focus:ring-2 focus:ring-blue-100 outline-none"
          ></textarea>
        </div>

        <div>
          <label for="service-summary" class="block text-sm font-semibold text-[#172B4D] mb-1.5">
            Resumo do Serviço Executado <span class="text-[#DE350B]">*</span>
          </label>
          <textarea
            id="service-summary"
            rows="3"
            placeholder="Descreva os procedimentos realizados, medições e testes..."
            class="w-full p-3.5 rounded-lg border border-[#C1C7D0] bg-[#FAFBFC] focus:bg-white focus:border-[#0052CC] focus:ring-2 focus:ring-blue-100 outline-none transition"
          ></textarea>
        </div>
      </section>

      <!-- 3. Evidência Fotográfica (Câmera / Upload com Compressão) -->
      <section class="bg-white rounded-xl border border-[#DFE1E6] shadow-sm p-4 space-y-3">
        <div class="flex items-center justify-between border-b border-[#EBECF0] pb-2">
          <h2 class="text-sm font-bold uppercase tracking-wider text-[#5E6C84]">
            2. Foto do Equipamento Atendido <span class="text-[#DE350B]">*</span>
          </h2>
          <span id="photo-size-badge" class="hidden text-xs font-medium text-[#006644] bg-[#E3FCEF] px-2 py-0.5 rounded">
            Otimizada 4G
          </span>
        </div>

        <p class="text-xs text-[#5E6C84]">
          Tire uma foto nítida do equipamento após o serviço. A imagem é comprimida automaticamente para envio rápido no 4G.
        </p>

        <!-- Input file oculto acionado pelo botão grande -->
        <input
          id="equipment-photo-input"
          type="file"
          accept="image/*"
          capture="environment"
          class="hidden"
        />

        <button
          type="button"
          id="btn-trigger-camera"
          class="w-full min-h-[52px] px-4 rounded-xl border-2 border-dashed border-[#0052CC] bg-[#DEEBFF]/50 hover:bg-[#DEEBFF] text-[#0052CC] font-semibold text-sm flex items-center justify-center gap-2.5 transition"
        >
          <svg class="w-6 h-6 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M3 9a2 2 0 012-2h.93a2 2 0 001.664-.89l.812-1.22A2 2 0 0110.07 4h3.86a2 2 0 011.664.89l.812 1.22A2 2 0 0018.07 7H19a2 2 0 012 2v9a2 2 0 01-2 2H5a2 2 0 01-2-2V9z" />
            <path stroke-linecap="round" stroke-linejoin="round" d="M15 13a3 3 0 11-6 0 3 3 0 016 0z" />
          </svg>
          <span id="camera-btn-text">Tirar Foto / Selecionar Imagem</span>
        </button>

        <!-- Pré-visualização da foto comprimida -->
        <div id="photo-preview-wrapper" class="hidden relative rounded-xl overflow-hidden border border-[#DFE1E6] bg-[#F4f5f7]">
          <img id="photo-preview-img" alt="Pré-visualização do equipamento" class="w-full max-h-64 object-contain mx-auto bg-black/5" />
          <button
            type="button"
            id="btn-remove-photo"
            class="absolute top-2 right-2 min-h-[40px] px-3 rounded-lg bg-[#DE350B] text-white text-xs font-semibold shadow-md flex items-center gap-1"
          >
            Remover
          </button>
        </div>
      </section>

      <!-- 4. Coleta de Assinatura Touch do Cliente -->
      <section class="bg-white rounded-xl border border-[#DFE1E6] shadow-sm p-4 space-y-3">
        <div class="flex items-center justify-between border-b border-[#EBECF0] pb-2">
          <h2 class="text-sm font-bold uppercase tracking-wider text-[#5E6C84]">
            3. Validação e Assinatura do Cliente <span class="text-[#DE350B]">*</span>
          </h2>
          <button
            type="button"
            id="btn-clear-signature"
            class="min-h-[44px] px-3 rounded-lg bg-[#EBECF0] hover:bg-[#DFE1E6] text-[#172B4D] text-xs font-semibold transition"
          >
            Limpar Assinatura
          </button>
        </div>

        <div>
          <label for="signer-name" class="block text-sm font-semibold text-[#172B4D] mb-1.5">
            Nome do Responsável que Assinou <span class="text-[#DE350B]">*</span>
          </label>
          <input
            id="signer-name"
            type="text"
            placeholder="Nome completo do responsável no local"
            class="w-full min-h-[46px] px-3.5 rounded-lg border border-[#C1C7D0] bg-[#FAFBFC] focus:bg-white focus:border-[#0052CC] focus:ring-2 focus:ring-blue-100 outline-none transition"
          />
        </div>

        <div>
          <span class="block text-xs font-medium text-[#5E6C84] mb-1.5">
            Peça ao cliente para assinar com o dedo no quadro abaixo:
          </span>
          <div id="signature-wrapper" class="signature-pad-container relative w-full h-44 rounded-xl border-2 border-dashed border-[#8993A4] bg-[#FAFBFC] overflow-hidden">
            <canvas id="signature-canvas" class="w-full h-full block cursor-crosshair"></canvas>
            <div id="signature-placeholder" class="pointer-events-none absolute inset-0 flex flex-col items-center justify-center text-[#8993A4]">
              <svg class="w-6 h-6 mb-1 opacity-70" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M15.232 5.232l3.536 3.536m-2.036-5.036a2.5 2.5 0 113.536 3.536L6.5 21.036H3v-3.572L16.732 3.732z" />
              </svg>
              <span class="text-xs font-medium">Assine aqui</span>
            </div>
            <!-- Linha guia de assinatura -->
            <div class="pointer-events-none absolute bottom-7 left-6 right-6 border-b border-[#C1C7D0]"></div>
          </div>
        </div>
      </section>

      <!-- Botão Principal de Finalização -->
      <div class="pt-1">
        <button
          type="button"
          id="btn-finish-os"
          class="w-full min-h-[52px] rounded-xl bg-[#0052CC] hover:bg-[#0747A6] active:scale-[0.99] text-white font-bold text-base shadow-md flex items-center justify-center gap-2 transition"
        >
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" />
          </svg>
          Finalizar e Gerar Comprovante
        </button>
      </div>

    </div>

    <!-- =========================================================
         VISÃO 2: COMPROVANTE DE ATENDIMENTO GERADO
         ========================================================= -->
    <div id="receipt-view" class="hidden space-y-4">

      <!-- Card Visual do Comprovante -->
      <article id="receipt-card" class="bg-white rounded-xl border border-[#DFE1E6] shadow-md overflow-hidden">
        <!-- Cabeçalho do Comprovante -->
        <div class="bg-[#006644] text-white px-4 py-4">
          <div class="flex items-center justify-between">
            <span class="text-xs font-bold uppercase tracking-wider bg-white/20 px-2.5 py-0.5 rounded">
              Comprovante de Atendimento
            </span>
            <span id="rec-os-code" class="text-xs font-mono font-semibold text-emerald-100"></span>
          </div>
          <h2 class="text-lg font-bold mt-2">Ordem de Serviço em Campo</h2>
          <p id="rec-datetime" class="text-xs text-emerald-100 mt-0.5"></p>
        </div>

        <!-- Corpo de Dados -->
        <div class="p-4 space-y-3.5 text-sm">
          <div class="grid grid-cols-1 gap-3 bg-[#F4F5F7] p-3.5 rounded-lg border border-[#EBECF0]">
            <div>
              <span class="block text-xs font-semibold uppercase text-[#5E6C84]">Cliente / Local</span>
              <span id="rec-client" class="font-bold text-[#172B4D]"></span>
            </div>
            <div class="grid grid-cols-2 gap-2 pt-2 border-t border-[#DFE1E6]">
              <div>
                <span class="block text-xs font-semibold uppercase text-[#5E6C84]">Equipamento / Série</span>
                <span id="rec-equip" class="font-semibold text-[#172B4D]"></span>
              </div>
              <div>
                <span class="block text-xs font-semibold uppercase text-[#5E6C84]">Status</span>
                <span id="rec-status-badge" class="inline-block mt-0.5 px-2 py-0.5 rounded text-xs font-bold"></span>
              </div>
            </div>
            <div class="pt-2 border-t border-[#DFE1E6]">
              <span class="block text-xs font-semibold uppercase text-[#5E6C84]">Técnico Responsável</span>
              <span id="rec-tech" class="font-medium text-[#172B4D]"></span>
            </div>
          </div>

          <!-- Motivo condicional se houver -->
          <div id="rec-pending-block" class="hidden p-3 rounded-lg bg-[#FFFAE6] border border-[#FFE380]">
            <span class="block text-xs font-bold uppercase text-[#974F0C]">Pendência / Reagendamento</span>
            <p id="rec-pending-text" class="text-sm text-[#172B4D] mt-1 whitespace-pre-line"></p>
          </div>

          <!-- Resumo do serviço -->
          <div>
            <span class="block text-xs font-semibold uppercase text-[#5E6C84] mb-1">Resumo do Serviço Executado</span>
            <p id="rec-summary" class="text-[#172B4D] bg-[#FAFBFC] p-3 rounded-lg border border-[#EBECF0] whitespace-pre-line leading-relaxed"></p>
          </div>

          <!-- Foto registrada -->
          <div>
            <span class="block text-xs font-semibold uppercase text-[#5E6C84] mb-1.5">Registro Fotográfico do Equipamento</span>
            <div class="rounded-lg overflow-hidden border border-[#DFE1E6] bg-[#F4F5F7]">
              <img id="rec-photo" alt="Foto do equipamento atendido" class="w-full max-h-72 object-contain mx-auto" />
            </div>
          </div>

          <!-- Assinatura registrada -->
          <div class="pt-2">
            <span class="block text-xs font-semibold uppercase text-[#5E6C84] mb-1.5">Assinatura de Aceite do Cliente</span>
            <div class="rounded-lg border border-[#DFE1E6] bg-[#FAFBFC] p-3 text-center">
              <img id="rec-signature" alt="Assinatura do cliente" class="max-h-28 mx-auto object-contain" />
              <div class="border-t border-[#C1C7D0] mt-2 pt-1.5">
                <span id="rec-signer" class="text-xs font-bold text-[#172B4D]"></span>
                <span class="block text-[11px] text-[#5E6C84]">Responsável pelo recebimento</span>
              </div>
            </div>
          </div>
        </div>
      </article>

      <!-- Ações do Comprovante (Ocultas na impressão) -->
      <section class="no-print space-y-2.5">
        <button
          type="button"
          id="btn-copy-confluence"
          class="w-full min-h-[48px] px-4 rounded-xl bg-[#0052CC] hover:bg-[#0747A6] text-white font-semibold text-sm shadow-sm flex items-center justify-center gap-2 transition"
        >
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M8 5H6a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2v-1M8 5a2 2 0 002 2h2a2 2 0 002-2M8 5a2 2 0 012-2h2a2 2 0 012 2m0 0h2a2 2 0 012 2v3m2 4H10m0 0l3-3m-3 3l3 3" />
          </svg>
          Copiar Resumo para Colar no Confluence
        </button>

        <div class="grid grid-cols-2 gap-2.5">
          <button
            type="button"
            id="btn-download-png"
            class="min-h-[48px] px-3 rounded-xl bg-[#00875A] hover:bg-[#006644] text-white font-semibold text-sm shadow-sm flex items-center justify-center gap-1.5 transition"
          >
            <svg class="w-5 h-5 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4" />
            </svg>
            Baixar PNG
          </button>

          <button
            type="button"
            id="btn-print-pdf"
            class="min-h-[48px] px-3 rounded-xl bg-white hover:bg-[#EBECF0] text-[#172B4D] border border-[#C1C7D0] font-semibold text-sm flex items-center justify-center gap-1.5 transition"
          >
            <svg class="w-5 h-5 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M17 17h2a2 2 0 002-2v-4a2 2 0 00-2-2H5a2 2 0 00-2 2v4a2 2 0 002 2h2m2 4h6a2 2 0 002-2v-4a2 2 0 00-2-2H9a2 2 0 00-2 2v4a2 2 0 002 2zm8-12V5a2 2 0 00-2-2H9a2 2 0 00-2 2v4h10z" />
            </svg>
            Imprimir / PDF
          </button>
        </div>

        <button
          type="button"
          id="btn-edit-again"
          class="w-full min-h-[46px] px-4 rounded-xl bg-[#EBECF0] hover:bg-[#DFE1E6] text-[#42526E] font-semibold text-sm transition"
        >
          Voltar e Editar Atendimento
        </button>
      </section>
    </div>

  </main>

  <!-- Script Completo da Aplicação -->
  <script>
    (function () {
      'use strict';

      /* =====================================================================
         UTILITÁRIO DE NOTIFICAÇÃO (TOAST) - Substitui alert()
         ===================================================================== */
      function showToast(message, type = 'info') {
        const container = document.getElementById('toast-container');
        const toast = document.createElement('div');

        const styles = {
          error: 'bg-[#DE350B] text-white',
          success: 'bg-[#006644] text-white',
          info: 'bg-[#172B4D] text-white'
        };

        toast.className = `${styles[type] || styles.info} px-4 py-3 rounded-xl shadow-lg text-sm font-medium mb-2 max-w-md w-full text-center transition-opacity duration-300`;
        toast.textContent = message;
        container.appendChild(toast);

        setTimeout(() => {
          toast.style.opacity = '0';
          setTimeout(() => toast.remove(), 300);
        }, 3200);
      }

      /* =====================================================================
         1. ORIENTAÇÕES DA ATIVIDADE EM CAMPO (Expandir/Recolher + Edição)
         ===================================================================== */
      const DEFAULT_GUIDE =
        "1. Apresente-se ao responsável no local e confirme o isolamento/segurança da área.\n" +
        "2. Verifique o número de série, estado físico e conexões do equipamento.\n" +
        "3. Execute o checklist preventivo/corretivo e valide o funcionamento.\n" +
        "4. Registre uma foto nítida do equipamento finalizado e colete a assinatura do cliente.";

      const STORAGE_GUIDE_KEY = 'confluence_field_os_guide_v1';

      const guideBody = document.getElementById('guide-body');
      const guideChevron = document.getElementById('guide-chevron');
      const btnToggleGuide = document.getElementById('btn-toggle-guide');
      const btnEditGuide = document.getElementById('btn-edit-guide');
      const btnEditGuideLabel = document.getElementById('btn-edit-guide-label');
      const guideReadMode = document.getElementById('guide-read-mode');
      const guideEditMode = document.getElementById('guide-edit-mode');
      const guideTextarea = document.getElementById('guide-textarea');
      const btnSaveGuide = document.getElementById('btn-save-guide');
      const btnResetGuide = document.getElementById('btn-reset-guide');

      let isGuideExpanded = true;
      let isEditingGuide = false;

      // Carrega orientação salva ou usa padrão (também suporta parâmetro ?roteiro= na URL do Confluence)
      function loadGuideText() {
        try {
          const urlParams = new URLSearchParams(window.location.search);
          const urlGuide = urlParams.get('roteiro');
          if (urlGuide && urlGuide.trim()) {
            return urlGuide.trim();
          }
          return localStorage.getItem(STORAGE_GUIDE_KEY) || DEFAULT_GUIDE;
        } catch (e) {
          return DEFAULT_GUIDE;
        }
      }

      function renderGuideText(text) {
        guideReadMode.textContent = text;
        guideTextarea.value = text;
      }

      renderGuideText(loadGuideText());

      // Expandir / Recolher
      btnToggleGuide.addEventListener('click', () => {
        isGuideExpanded = !isGuideExpanded;
        guideBody.classList.toggle('hidden', !isGuideExpanded);
        guideChevron.style.transform = isGuideExpanded ? 'rotate(0deg)' : 'rotate(-90deg)';
        btnToggleGuide.setAttribute('aria-expanded', String(isGuideExpanded));
      });

      // Alternar modo edição
      btnEditGuide.addEventListener('click', () => {
        if (!isGuideExpanded) {
          isGuideExpanded = true;
          guideBody.classList.remove('hidden');
          guideChevron.style.transform = 'rotate(0deg)';
        }
        isEditingGuide = !isEditingGuide;
        guideReadMode.classList.toggle('hidden', isEditingGuide);
        guideEditMode.classList.toggle('hidden', !isEditingGuide);
        btnEditGuideLabel.textContent = isEditingGuide ? 'Cancelar' : 'Editar';
        if (isEditingGuide) guideTextarea.focus();
      });

      // Salvar roteiro editado
      btnSaveGuide.addEventListener('click', () => {
        const updated = guideTextarea.value.trim() || DEFAULT_GUIDE;
        try {
          localStorage.setItem(STORAGE_GUIDE_KEY, updated);
        } catch (e) { /* Ignora erro de storage privado */ }
        renderGuideText(updated);
        isEditingGuide = false;
        guideReadMode.classList.remove('hidden');
        guideEditMode.classList.add('hidden');
        btnEditGuideLabel.textContent = 'Editar';
        showToast('Roteiro de orientação atualizado!', 'success');
      });

      // Restaurar roteiro padrão
      btnResetGuide.addEventListener('click', () => {
        try {
          localStorage.removeItem(STORAGE_GUIDE_KEY);
        } catch (e) { /* Ignora */ }
        renderGuideText(DEFAULT_GUIDE);
        showToast('Roteiro padrão restaurado.', 'info');
      });

      /* =====================================================================
         2. STATUS DO ATENDIMENTO & CAMPO CONDICIONAL
         ===================================================================== */
      const statusButtons = document.querySelectorAll('.status-btn');
      const statusInput = document.getElementById('attendance-status');
      const conditionalBox = document.getElementById('conditional-pending-box');
      const pendingReasonInput = document.getElementById('pending-reason');

      function updateStatusUI(selectedStatus) {
        statusInput.value = selectedStatus;

        statusButtons.forEach((btn) => {
          const st = btn.getAttribute('data-status');
          const isSelected = st === selectedStatus;

          // Reseta classes
          btn.className = 'status-btn min-h-[46px] px-3 rounded-lg border-2 font-semibold text-sm flex items-center justify-center gap-2 transition';

          if (!isSelected) {
            btn.classList.add('border-[#DFE1E6]', 'bg-[#FAFBFC]', 'text-[#42526E]');
          } else if (st === 'Concluído') {
            btn.classList.add('border-[#00875A]', 'bg-[#E3FCEF]', 'text-[#006644]');
          } else if (st === 'Pendente de peça') {
            btn.classList.add('border-[#FF991F]', 'bg-[#FFFAE6]', 'text-[#974F0C]');
          } else {
            btn.classList.add('border-[#DE350B]', 'bg-[#FFEBE6]', 'text-[#BF2600]');
          }
        });

        // Mostra ou oculta campo condicional
        if (selectedStatus === 'Concluído') {
          conditionalBox.classList.add('hidden');
        } else {
          conditionalBox.classList.remove('hidden');
        }
      }

      statusButtons.forEach((btn) => {
        btn.addEventListener('click', () => {
          updateStatusUI(btn.getAttribute('data-status'));
        });
      });

      /* =====================================================================
         3. CAPTURA / UPLOAD DE FOTO COM COMPRESSÃO AUTOMÁTICA EM CANVAS
         ===================================================================== */
      const photoInput = document.getElementById('equipment-photo-input');
      const btnTriggerCamera = document.getElementById('btn-trigger-camera');
      const cameraBtnText = document.getElementById('camera-btn-text');
      const photoPreviewWrapper = document.getElementById('photo-preview-wrapper');
      const photoPreviewImg = document.getElementById('photo-preview-img');
      const btnRemovePhoto = document.getElementById('btn-remove-photo');
      const photoSizeBadge = document.getElementById('photo-size-badge');

      let compressedPhotoDataUrl = '';

      btnTriggerCamera.addEventListener('click', () => {
        photoInput.click();
      });

      /**
       * Redimensiona e comprime a imagem via Canvas para economizar dados no 4G
       * Máximo de 1024px no maior lado, JPEG qualidade 0.75
       */
      function compressImageFile(file) {
        return new Promise((resolve, reject) => {
          const reader = new FileReader();
          reader.onerror = () => reject(new Error('Falha ao ler arquivo de imagem.'));
          reader.onload = (event) => {
            const img = new Image();
            img.onerror = () => reject(new Error('Imagem inválida.'));
            img.onload = () => {
              const MAX_DIM = 1024;
              let width = img.width;
              let height = img.height;

              if (width > height && width > MAX_DIM) {
                height = Math.round((height * MAX_DIM) / width);
                width = MAX_DIM;
              } else if (height >= width && height > MAX_DIM) {
                width = Math.round((width * MAX_DIM) / height);
                height = MAX_DIM;
              }

              const canvas = document.createElement('canvas');
              canvas.width = width;
              canvas.height = height;
              const ctx = canvas.getContext('2d');
              ctx.fillStyle = '#FFFFFF';
              ctx.fillRect(0, 0, width, height);
              ctx.drawImage(img, 0, 0, width, height);

              const dataUrl = canvas.toDataURL('image/jpeg', 0.75);
              resolve(dataUrl);
            };
            img.src = event.target.result;
          };
          reader.readAsDataURL(file);
        });
      }

      photoInput.addEventListener('change', async (e) => {
        const file = e.target.files && e.target.files[0];
        if (!file) return;

        cameraBtnText.textContent = 'Processando foto...';
        try {
          compressedPhotoDataUrl = await compressImageFile(file);
          photoPreviewImg.src = compressedPhotoDataUrl;
          photoPreviewWrapper.classList.remove('hidden');

          // Calcula tamanho aproximado em KB
          const approxKb = Math.round((compressedPhotoDataUrl.length * 3) / 4 / 1024);
          photoSizeBadge.textContent = `Otimizada (${approxKb} KB)`;
          photoSizeBadge.classList.remove('hidden');
          cameraBtnText.textContent = 'Trocar Foto do Equipamento';
        } catch (err) {
          showToast('Não foi possível processar a foto. Tente novamente.', 'error');
          cameraBtnText.textContent = 'Tirar Foto / Selecionar Imagem';
        }
      });

      btnRemovePhoto.addEventListener('click', () => {
        compressedPhotoDataUrl = '';
        photoInput.value = '';
        photoPreviewImg.src = '';
        photoPreviewWrapper.classList.add('hidden');
        photoSizeBadge.classList.add('hidden');
        cameraBtnText.textContent = 'Tirar Foto / Selecionar Imagem';
      });

      /* =====================================================================
         4. ASSINATURA TOUCH DO CLIENTE (HTML5 CANVAS RESPONSIVO)
         ===================================================================== */
      const sigCanvas = document.getElementById('signature-canvas');
      const sigWrapper = document.getElementById('signature-wrapper');
      const sigPlaceholder = document.getElementById('signature-placeholder');
      const btnClearSig = document.getElementById('btn-clear-signature');
      const sigCtx = sigCanvas.getContext('2d');

      let isDrawing = false;
      let hasSignature = false;
      let lastX = 0;
      let lastY = 0;

      // Ajusta resolução interna do canvas para telas Retina / High-DPI sem perder traço ao redimensionar
      function resizeSignatureCanvas(preserveContent = true) {
        const rect = sigWrapper.getBoundingClientRect();
        if (rect.width === 0 || rect.height === 0) return;

        let tempDataUrl = null;
        if (preserveContent && hasSignature) {
          tempDataUrl = sigCanvas.toDataURL('image/png');
        }

        const dpr = Math.max(window.devicePixelRatio || 1, 1);
        sigCanvas.width = rect.width * dpr;
        sigCanvas.height = rect.height * dpr;

        sigCtx.setTransform(1, 0, 0, 1, 0, 0);
        sigCtx.scale(dpr, dpr);
        sigCtx.lineWidth = 2.6;
        sigCtx.lineCap = 'round';
        sigCtx.lineJoin = 'round';
        sigCtx.strokeStyle = '#172B4D';

        if (tempDataUrl) {
          const img = new Image();
          img.onload = () => {
            sigCtx.drawImage(img, 0, 0, rect.width, rect.height);
          };
          img.src = tempDataUrl;
        }
      }

      window.addEventListener('load', () => resizeSignatureCanvas(false));
      window.addEventListener('resize', () => resizeSignatureCanvas(true));

      function getCanvasCoords(e) {
        const rect = sigCanvas.getBoundingClientRect();
        const clientX = e.touches ? e.touches[0].clientX : e.clientX;
        const clientY = e.touches ? e.touches[0].clientY : e.clientY;
        return {
          x: clientX - rect.left,
          y: clientY - rect.top
        };
      }

      function startStroke(e) {
        if (e.cancelable) e.preventDefault();
        isDrawing = true;
        const pos = getCanvasCoords(e);
        lastX = pos.x;
        lastY = pos.y;

        // Desenha ponto inicial caso seja um toque curto
        sigCtx.beginPath();
        sigCtx.arc(lastX, lastY, 1.2, 0, Math.PI * 2);
        sigCtx.fillStyle = '#172B4D';
        sigCtx.fill();

        if (!hasSignature) {
          hasSignature = true;
          sigPlaceholder.classList.add('hidden');
        }
      }

      function moveStroke(e) {
        if (!isDrawing) return;
        if (e.cancelable) e.preventDefault();
        const pos = getCanvasCoords(e);
        sigCtx.beginPath();
        sigCtx.moveTo(lastX, lastY);
        sigCtx.lineTo(pos.x, pos.y);
        sigCtx.stroke();
        lastX = pos.x;
        lastY = pos.y;
      }

      function endStroke() {
        isDrawing = false;
      }

      // Eventos Pointer / Touch / Mouse para máxima compatibilidade mobile
      sigCanvas.addEventListener('pointerdown', startStroke);
      sigCanvas.addEventListener('pointermove', moveStroke);
      window.addEventListener('pointerup', endStroke);

      sigCanvas.addEventListener('touchstart', startStroke, { passive: false });
      sigCanvas.addEventListener('touchmove', moveStroke, { passive: false });
      sigCanvas.addEventListener('touchend', endStroke);

      btnClearSig.addEventListener('click', () => {
        const rect = sigWrapper.getBoundingClientRect();
        sigCtx.clearRect(0, 0, rect.width, rect.height);
        hasSignature = false;
        sigPlaceholder.classList.remove('hidden');
      });

      /* =====================================================================
         5. GERAÇÃO DO COMPROVANTE, CÓPIA CONFLUENCE E EXPORTAÇÃO PNG
         ===================================================================== */
      const formView = document.getElementById('form-view');
      const receiptView = document.getElementById('receipt-view');
      const headerBadge = document.getElementById('header-badge');
      const btnFinishOs = document.getElementById('btn-finish-os');
      const btnEditAgain = document.getElementById('btn-edit-again');
      const btnCopyConfluence = document.getElementById('btn-copy-confluence');
      const btnDownloadPng = document.getElementById('btn-download-png');
      const btnPrintPdf = document.getElementById('btn-print-pdf');

      let currentRecord = null;

      function formatDateTimeBR(date) {
        return date.toLocaleString('pt-BR', {
          day: '2-digit',
          month: '2-digit',
          year: 'numeric',
          hour: '2-digit',
          minute: '2-digit'
        });
      }

      btnFinishOs.addEventListener('click', () => {
        const techName = document.getElementById('tech-name').value.trim();
        const clientLocation = document.getElementById('client-location').value.trim();
        const equipmentSerial = document.getElementById('equipment-serial').value.trim();
        const status = statusInput.value;
        const pendingReason = pendingReasonInput.value.trim();
        const serviceSummary = document.getElementById('service-summary').value.trim();
        const signerName = document.getElementById('signer-name').value.trim();

        // Validações com feedback claro
        if (!techName) {
          showToast('Informe o nome do técnico responsável.', 'error');
          document.getElementById('tech-name').focus();
          return;
        }
        if (!clientLocation) {
          showToast('Informe o cliente ou local de atendimento.', 'error');
          document.getElementById('client-location').focus();
          return;
        }
        if (!equipmentSerial) {
          showToast('Informe a identificação / nº de série do equipamento.', 'error');
          document.getElementById('equipment-serial').focus();
          return;
        }
        if (status !== 'Concluído' && !pendingReason) {
          showToast('Descreva a peça pendente ou motivo do reagendamento.', 'error');
          pendingReasonInput.focus();
          return;
        }
        if (!serviceSummary) {
          showToast('Preencha o resumo do serviço executado.', 'error');
          document.getElementById('service-summary').focus();
          return;
        }
        if (!compressedPhotoDataUrl) {
          showToast('Tire ou selecione uma foto do equipamento atendido.', 'error');
          return;
        }
        if (!signerName) {
          showToast('Informe o nome do responsável que assinou.', 'error');
          document.getElementById('signer-name').focus();
          return;
        }
        if (!hasSignature) {
          showToast('Colete a assinatura do cliente no quadro antes de finalizar.', 'error');
          return;
        }

        const now = new Date();
        const osCode = 'OS-' + now.getFullYear() + String(now.getMonth() + 1).padStart(2, '0') + String(now.getDate()).padStart(2, '0') + '-' + String(now.getHours()).padStart(2, '0') + String(now.getMinutes()).padStart(2, '0');
        const signatureDataUrl = sigCanvas.toDataURL('image/png');

        currentRecord = {
          osCode,
          dateTimeStr: formatDateTimeBR(now),
          techName,
          clientLocation,
          equipmentSerial,
          status,
          pendingReason,
          serviceSummary,
          signerName,
          photoDataUrl: compressedPhotoDataUrl,
          signatureDataUrl
        };

        // Preenche o comprovante visual
        document.getElementById('rec-os-code').textContent = currentRecord.osCode;
        document.getElementById('rec-datetime').textContent = `Registrado em ${currentRecord.dateTimeStr}`;
        document.getElementById('rec-client').textContent = currentRecord.clientLocation;
        document.getElementById('rec-equip').textContent = currentRecord.equipmentSerial;
        document.getElementById('rec-tech').textContent = currentRecord.techName;
        document.getElementById('rec-summary').textContent = currentRecord.serviceSummary;
        document.getElementById('rec-photo').src = currentRecord.photoDataUrl;
        document.getElementById('rec-signature').src = currentRecord.signatureDataUrl;
        document.getElementById('rec-signer').textContent = currentRecord.signerName;

        const badge = document.getElementById('rec-status-badge');
        badge.textContent = currentRecord.status;
        badge.className = 'inline-block mt-0.5 px-2.5 py-0.5 rounded text-xs font-bold';
        if (currentRecord.status === 'Concluído') {
          badge.classList.add('bg-[#E3FCEF]', 'text-[#006644]');
        } else if (currentRecord.status === 'Pendente de peça') {
          badge.classList.add('bg-[#FFFAE6]', 'text-[#974F0C]');
        } else {
          badge.classList.add('bg-[#FFEBE6]', 'text-[#BF2600]');
        }

        const recPendingBlock = document.getElementById('rec-pending-block');
        if (currentRecord.status !== 'Concluído' && currentRecord.pendingReason) {
          document.getElementById('rec-pending-text').textContent = currentRecord.pendingReason;
          recPendingBlock.classList.remove('hidden');
        } else {
          recPendingBlock.classList.add('hidden');
        }

        // Alterna para visão do comprovante
        formView.classList.add('hidden');
        receiptView.classList.remove('hidden');
        headerBadge.textContent = 'Finalizado';
        window.scrollTo({ top: 0, behavior: 'smooth' });
        showToast('Comprovante gerado com sucesso!', 'success');
      });

      // Voltar para editar
      btnEditAgain.addEventListener('click', () => {
        receiptView.classList.add('hidden');
        formView.classList.remove('hidden');
        headerBadge.textContent = 'Em preenchimento';
        resizeSignatureCanvas(true);
        window.scrollTo({ top: 0, behavior: 'smooth' });
      });

      // Copiar resumo formatado para colar no Confluence (utilizando textarea + execCommand para compatibilidade)
      btnCopyConfluence.addEventListener('click', () => {
        if (!currentRecord) return;

        const lines = [
          `📋 *Registro de Atendimento em Campo — ${currentRecord.osCode}*`,
          `• *Data/Hora:* ${currentRecord.dateTimeStr}`,
          `• *Cliente / Local:* ${currentRecord.clientLocation}`,
          `• *Equipamento / Série:* ${currentRecord.equipmentSerial}`,
          `• *Técnico:* ${currentRecord.techName}`,
          `• *Status:* ${currentRecord.status}`
        ];

        if (currentRecord.status !== 'Concluído' && currentRecord.pendingReason) {
          lines.push(`• *Pendência / Reagendamento:* ${currentRecord.pendingReason}`);
        }

        lines.push(`• *Resumo do Serviço:* ${currentRecord.serviceSummary}`);
        lines.push(`• *Validado por (Assinatura coletada):* ${currentRecord.signerName}`);

        const textToCopy = lines.join('\n');

        const tempTextarea = document.createElement('textarea');
        tempTextarea.value = textToCopy;
        tempTextarea.style.position = 'fixed';
        tempTextarea.style.opacity = '0';
        document.body.appendChild(tempTextarea);
        tempTextarea.select();
        tempTextarea.setSelectionRange(0, 99999);

        try {
          document.execCommand('copy');
          showToast('Resumo copiado! Cole diretamente na página do Confluence.', 'success');
        } catch (err) {
          showToast('Não foi possível copiar automaticamente.', 'error');
        } finally {
          document.body.removeChild(tempTextarea);
        }
      });

      // Imprimir / Salvar como PDF
      btnPrintPdf.addEventListener('click', () => {
        window.print();
      });

      // Gerar e Baixar Comprovante Consolidado em PNG (Canvas offscreen com dados, foto e assinatura)
      btnDownloadPng.addEventListener('click', async () => {
        if (!currentRecord) return;
        showToast('Gerando imagem PNG do comprovante...', 'info');

        try {
          const loadImg = (src) =>
            new Promise((res, rej) => {
              const i = new Image();
              i.onload = () => res(i);
              i.onerror = rej;
              i.src = src;
            });

          const [photoImg, sigImg] = await Promise.all([
            loadImg(currentRecord.photoDataUrl),
            loadImg(currentRecord.signatureDataUrl)
          ]);

          const W = 800;
          const P = 36;
          const contentW = W - P * 2;

          // Calcula altura proporcional da foto
          const maxPhotoH = 380;
          const photoRatio = Math.min(contentW / photoImg.width, maxPhotoH / photoImg.height);
          const drawPhotoW = photoImg.width * photoRatio;
          const drawPhotoH = photoImg.height * photoRatio;

          // Canvas temporário para medir quebras de linha
          const measureCanvas = document.createElement('canvas');
          const mCtx = measureCanvas.getContext('2d');

          function wrapLines(ctx, text, maxWidth) {
            const rawLines = text.split('\n');
            const out = [];
            rawLines.forEach((line) => {
              const words = line.split(' ');
              let current = '';
              words.forEach((word) => {
                const test = current ? current + ' ' + word : word;
                if (ctx.measureText(test).width > maxWidth && current) {
                  out.push(current);
                  current = word;
                } else {
                  current = test;
                }
              });
              out.push(current);
            });
            return out;
          }

          mCtx.font = '18px Inter, sans-serif';
          const summaryLines = wrapLines(mCtx, currentRecord.serviceSummary, contentW - 24);
          const pendingLines = currentRecord.status !== 'Concluído' && currentRecord.pendingReason
            ? wrapLines(mCtx, currentRecord.pendingReason, contentW - 24)
            : [];

          const pendingBlockH = pendingLines.length > 0 ? 48 + pendingLines.length * 24 : 0;
          const summaryBlockH = 54 + summaryLines.length * 25;
          const totalH = 120 + 190 + pendingBlockH + summaryBlockH + drawPhotoH + 240;

          const outCanvas = document.createElement('canvas');
          outCanvas.width = W;
          outCanvas.height = totalH;
          const ctx = outCanvas.getContext('2d');

          // Fundo branco
          ctx.fillStyle = '#FFFFFF';
          ctx.fillRect(0, 0, W, totalH);

          // Cabeçalho verde
          ctx.fillStyle = '#006644';
          ctx.fillRect(0, 0, W, 104);
          ctx.fillStyle = '#FFFFFF';
          ctx.font = 'bold 24px Inter, sans-serif';
          ctx.fillText('Comprovante de Atendimento em Campo', P, 46);
          ctx.font = '16px Inter, sans-serif';
          ctx.fillStyle = '#D1FAE5';
          ctx.fillText(`${currentRecord.osCode}  •  ${currentRecord.dateTimeStr}`, P, 78);

          let y = 135;

          // Bloco de dados principais
          ctx.fillStyle = '#172B4D';
          ctx.font = 'bold 17px Inter, sans-serif';
          ctx.fillText(`Cliente / Local: ${currentRecord.clientLocation}`, P, y);
          y += 30;
          ctx.fillText(`Equipamento / Série: ${currentRecord.equipmentSerial}`, P, y);
          y += 30;
          ctx.font = '17px Inter, sans-serif';
          ctx.fillText(`Técnico: ${currentRecord.techName}`, P, y);
          y += 30;
          ctx.font = 'bold 17px Inter, sans-serif';
          ctx.fillText(`Status: ${currentRecord.status}`, P, y);
          y += 32;

          // Pendência (se existir)
          if (pendingLines.length > 0) {
            ctx.fillStyle = '#FFFAE6';
            ctx.fillRect(P, y, contentW, pendingBlockH - 12);
            ctx.fillStyle = '#974F0C';
            ctx.font = 'bold 15px Inter, sans-serif';
            ctx.fillText('PENDÊNCIA / REAGENDAMENTO:', P + 12, y + 24);
            ctx.fillStyle = '#172B4D';
            ctx.font = '17px Inter, sans-serif';
            pendingLines.forEach((ln, idx) => {
              ctx.fillText(ln, P + 12, y + 48 + idx * 24);
            });
            y += pendingBlockH + 8;
          }

          // Resumo
          ctx.fillStyle = '#5E6C84';
          ctx.font = 'bold 15px Inter, sans-serif';
          ctx.fillText('RESUMO DO SERVIÇO EXECUTADO:', P, y);
          y += 26;
          ctx.fillStyle = '#172B4D';
          ctx.font = '18px Inter, sans-serif';
          summaryLines.forEach((ln) => {
            ctx.fillText(ln, P, y);
            y += 25;
          });
          y += 18;

          // Foto
          ctx.fillStyle = '#5E6C84';
          ctx.font = 'bold 15px Inter, sans-serif';
          ctx.fillText('REGISTRO FOTOGRÁFICO:', P, y);
          y += 14;
          const photoX = P + (contentW - drawPhotoW) / 2;
          ctx.drawImage(photoImg, photoX, y, drawPhotoW, drawPhotoH);
          ctx.strokeStyle = '#DFE1E6';
          ctx.strokeRect(photoX, y, drawPhotoW, drawPhotoH);
          y += drawPhotoH + 30;

          // Assinatura
          ctx.fillStyle = '#5E6C84';
          ctx.font = 'bold 15px Inter, sans-serif';
          ctx.fillText('ASSINATURA DO CLIENTE:', P, y);
          y += 12;
          const sigBoxH = 120;
          ctx.strokeStyle = '#C1C7D0';
          ctx.strokeRect(P, y, contentW, sigBoxH);
          const sigRatio = Math.min((contentW - 40) / sigImg.width, (sigBoxH - 20) / sigImg.height);
          const drawSigW = sigImg.width * sigRatio;
          const drawSigH = sigImg.height * sigRatio;
          ctx.drawImage(sigImg, P + (contentW - drawSigW) / 2, y + (sigBoxH - drawSigH) / 2, drawSigW, drawSigH);
          y += sigBoxH + 24;

          ctx.fillStyle = '#172B4D';
          ctx.font = 'bold 16px Inter, sans-serif';
          ctx.textAlign = 'center';
          ctx.fillText(`${currentRecord.signerName} (Responsável no Local)`, W / 2, y);

          // Download
          const link = document.createElement('a');
          link.download = `${currentRecord.osCode}.png`;
          link.href = outCanvas.toDataURL('image/png');
          document.body.appendChild(link);
          link.click();
          document.body.removeChild(link);

          showToast('Imagem PNG baixada com sucesso!', 'success');
        } catch (err) {
          showToast('Erro ao gerar PNG. Use a opção Imprimir / PDF.', 'error');
        }
      });
    })();
  </script>
</body>
</html>
