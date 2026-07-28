/**
 * AIVG S.A.S. — Funcionalidad global
 * Navegación, animaciones progresivas, contadores, diálogos, mapa y preferencias.
 */
(() => {
  'use strict';

  const SELECTOR_FOCUSABLE = [
    'a[href]',
    'button:not([disabled])',
    'input:not([disabled]):not([type="hidden"])',
    'select:not([disabled])',
    'textarea:not([disabled])',
    '[tabindex]:not([tabindex="-1"])'
  ].join(',');

  const state = {
    quoteStep: 1,
    lastTrigger: null
  };

  const qs = (selector, scope = document) => scope.querySelector(selector);
  const qsa = (selector, scope = document) => Array.from(scope.querySelectorAll(selector));

  const setHeaderState = (() => {
    const header = qs('.site-header');
    let scheduled = false;
    return () => {
      if (!header || scheduled) return;
      scheduled = true;
      window.requestAnimationFrame(() => {
        header.classList.toggle('scrolled', window.scrollY > 18);
        scheduled = false;
      });
    };
  })();

  const initHeader = () => {
    const menuToggle = qs('.menu-toggle');
    const nav = qs('.main-nav');
    if (!menuToggle || !nav) return;

    const closeMenu = () => {
      nav.classList.remove('open');
      menuToggle.setAttribute('aria-expanded', 'false');
      menuToggle.setAttribute('aria-label', 'Abrir menú principal');
      document.body.classList.remove('menu-open');
    };

    menuToggle.addEventListener('click', () => {
      const isOpen = !nav.classList.contains('open');
      nav.classList.toggle('open', isOpen);
      menuToggle.setAttribute('aria-expanded', String(isOpen));
      menuToggle.setAttribute('aria-label', isOpen ? 'Cerrar menú principal' : 'Abrir menú principal');
      document.body.classList.toggle('menu-open', isOpen);
      if (isOpen) qs('a', nav)?.focus();
    });

    nav.addEventListener('click', event => {
      if (event.target.closest('a')) closeMenu();
    });

    document.addEventListener('click', event => {
      if (!nav.classList.contains('open')) return;
      if (!event.target.closest('.header-inner')) closeMenu();
    });

    document.addEventListener('keydown', event => {
      if (event.key === 'Escape' && nav.classList.contains('open')) {
        closeMenu();
        menuToggle.focus();
      }
    });

    window.addEventListener('resize', () => {
      if (window.innerWidth > 920) closeMenu();
    }, { passive: true });
  };

  const initReveals = () => {
    const elements = qsa('.reveal');
    if (!elements.length) return;
    if (!('IntersectionObserver' in window)) {
      elements.forEach(element => element.classList.add('visible'));
      return;
    }

    const observer = new IntersectionObserver(entries => {
      entries.forEach(entry => {
        if (!entry.isIntersecting) return;
        entry.target.classList.add('visible');
        observer.unobserve(entry.target);
      });
    }, { threshold: 0.12, rootMargin: '0px 0px -30px' });

    elements.forEach(element => observer.observe(element));
  };

  const initCounters = () => {
    const counters = qsa('[data-counter]');
    if (!counters.length) return;

    const prefersReducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
    const animate = () => {
      counters.forEach(element => {
        const target = Number(element.dataset.counter || 0);
        if (prefersReducedMotion) {
          element.textContent = String(target);
          return;
        }
        const duration = 1000;
        const start = performance.now();
        const tick = now => {
          const progress = Math.min((now - start) / duration, 1);
          const eased = 1 - Math.pow(1 - progress, 3);
          element.textContent = String(Math.round(target * eased));
          if (progress < 1) window.requestAnimationFrame(tick);
        };
        window.requestAnimationFrame(tick);
      });
    };

    const panel = qs('.stats-panel');
    if (!panel || !('IntersectionObserver' in window)) {
      animate();
      return;
    }

    const observer = new IntersectionObserver(entries => {
      if (!entries.some(entry => entry.isIntersecting)) return;
      animate();
      observer.disconnect();
    }, { threshold: 0.25 });
    observer.observe(panel);
  };

  const isDialogOpen = dialog => dialog && dialog.open;

  const updateBodyDialogState = () => {
    document.body.classList.toggle('dialog-open', Boolean(qs('dialog[open]')));
  };

  const openDialog = (dialog, trigger = null) => {
    if (!dialog) return;
    state.lastTrigger = trigger || document.activeElement;
    if (typeof dialog.showModal === 'function') dialog.showModal();
    else dialog.setAttribute('open', '');
    updateBodyDialogState();
    window.setTimeout(() => qs(SELECTOR_FOCUSABLE, dialog)?.focus(), 20);
  };

  const closeDialog = dialog => {
    if (!dialog || !isDialogOpen(dialog)) return;
    if (typeof dialog.close === 'function') dialog.close();
    else dialog.removeAttribute('open');
    updateBodyDialogState();
    if (state.lastTrigger instanceof HTMLElement && document.contains(state.lastTrigger)) {
      state.lastTrigger.focus();
    }
  };

  const validateContainer = container => {
    let valid = true;
    const fields = qsa('input, select, textarea', container).filter(field => field.required && !field.disabled);
    fields.forEach(field => {
      const fieldValid = field.checkValidity();
      field.setAttribute('aria-invalid', String(!fieldValid));
      if (!fieldValid && valid) {
        field.focus();
        valid = false;
      }
    });
    return valid;
  };

  const initQuoteDialog = () => {
    const dialog = qs('#quote-dialog');
    const form = qs('#quote-form');
    if (!dialog || !form) return;

    const steps = qsa('.quote-step', dialog);
    const progress = qsa('.quote-progress span', dialog);

    const setStep = nextStep => {
      state.quoteStep = Math.max(1, Math.min(3, nextStep));
      steps.forEach(step => {
        const active = Number(step.dataset.step) === state.quoteStep;
        step.classList.toggle('active', active);
        step.setAttribute('aria-hidden', String(!active));
      });
      progress.forEach((item, index) => item.classList.toggle('active', index < state.quoteStep));
      const activeStep = steps.find(step => step.classList.contains('active'));
      window.setTimeout(() => qs('input, select, textarea, button', activeStep)?.focus(), 20);
    };

    qsa('[data-open-quote]').forEach(button => {
      button.addEventListener('click', () => {
        const requestedService = button.dataset.quoteService;
        const parentDialog = button.closest('dialog');
        const restoreTarget = parentDialog && parentDialog !== dialog ? state.lastTrigger : button;
        if (parentDialog && parentDialog !== dialog && parentDialog.open) {
          parentDialog.close();
          updateBodyDialogState();
        }
        form.reset();
        qsa('[aria-invalid="true"]', form).forEach(field => field.removeAttribute('aria-invalid'));
        const status = qs('.form-status', form);
        if (status) {
          status.textContent = '';
          status.className = 'form-status';
        }
        if (requestedService) {
          const radio = qsa('input[name="quoteService"]', form)
            .find(input => input.value === requestedService);
          if (radio) radio.checked = true;
        }
        setStep(1);
        openDialog(dialog, restoreTarget);
      });
    });

    qsa('[data-dialog-close]', dialog).forEach(button => {
      button.addEventListener('click', () => closeDialog(dialog));
    });

    dialog.addEventListener('click', event => {
      if (event.target === dialog) closeDialog(dialog);
    });

    qsa('[data-quote-next]', dialog).forEach(button => {
      button.addEventListener('click', () => {
        const activeStep = qs('.quote-step.active', dialog);
        if (activeStep && validateContainer(activeStep)) setStep(state.quoteStep + 1);
      });
    });

    qsa('[data-quote-prev]', dialog).forEach(button => {
      button.addEventListener('click', () => setStep(state.quoteStep - 1));
    });

    dialog.addEventListener('close', updateBodyDialogState);
  };

  const serviceData = Object.freeze({
    civil: {
      title: 'Ingeniería y obras civiles',
      intro: 'Soluciones para construir, adecuar, mantener y supervisar activos físicos con enfoque en seguridad, calidad y control de recursos.',
      benefits: ['Interlocución técnica centralizada', 'Planeación de cantidades, cronograma y entregables', 'Control documental y trazabilidad', 'Adaptación a entornos industriales y operación continua'],
      scope: ['Cimentaciones y movimiento de tierras', 'Estructuras en concreto y acero', 'Mampostería y acabados', 'Instalaciones hidráulicas y eléctricas', 'Cubiertas y pisos industriales', 'Remodelaciones y mantenimiento locativo', 'Reforzamiento estructural', 'Lavado de fachadas', 'Interventoría y supervisión técnica']
    },
    telecom: {
      title: 'Telecomunicaciones y redes',
      intro: 'Diseño, instalación, certificación y mantenimiento de infraestructura de conectividad para operaciones empresariales y redes críticas.',
      benefits: ['Diagnóstico con equipos especializados', 'Reducción de fallas e indisponibilidad', 'Documentación de pruebas y enlaces', 'Escalabilidad para el crecimiento operativo'],
      scope: ['Fibra óptica monomodo y multimodo', 'Última milla y backbone', 'Cableado estructurado', 'Racks, switches y routers', 'Data center y ordenamiento técnico', 'Pruebas OTDR, Power Meter y VFL', 'Fusión y empalmes', 'Mantenimiento preventivo y correctivo']
    },
    ambiental: {
      title: 'Gestión ambiental',
      intro: 'Consultoría y estudios para anticipar impactos, gestionar permisos, fortalecer el desempeño ambiental y apoyar decisiones de inversión.',
      benefits: ['Identificación temprana de riesgos ambientales', 'Soporte técnico para trámites y autoridades', 'Indicadores de sostenibilidad y descarbonización', 'Análisis cartográfico y territorial'],
      scope: ['Estudios de impacto ambiental', 'Auditorías y estudios de riesgo', 'Huella de carbono y análisis de ciclo de vida', 'Permisos y gestión de vertimientos', 'PUEAA', 'SIG y cartografía', 'Hidrología', 'Monitoreo ambiental', 'Apoyo técnico para PTAR']
    },
    sst: {
      title: 'Seguridad y Salud en el Trabajo',
      intro: 'Acompañamiento para estructurar, implementar, verificar y mejorar el SG-SST y los controles de actividades de alto riesgo.',
      benefits: ['Organización del cumplimiento', 'Prevención de incidentes y pérdidas', 'Fortalecimiento de competencias', 'Evidencia documental para auditorías y contratos'],
      scope: ['Implementación y mejora del SG-SST', 'Estándares mínimos aplicables', 'Auditorías e inspecciones', 'Investigación de accidentes', 'Capacitaciones y brigadas', 'Planes de emergencia', 'PESV', 'Trabajo en alturas', 'Espacios confinados', 'Inspección y control de equipos']
    }
  });

  const appendList = (parent, title, items) => {
    const heading = document.createElement('h3');
    heading.textContent = title;
    const list = document.createElement('ul');
    items.forEach(item => {
      const li = document.createElement('li');
      li.textContent = item;
      list.append(li);
    });
    parent.append(heading, list);
  };

  const initServiceDialog = () => {
    const dialog = qs('#service-dialog');
    const title = qs('#service-dialog-title', dialog || document);
    const content = qs('#service-dialog-content', dialog || document);
    if (!dialog || !title || !content) return;

    qsa('[data-service-detail]').forEach(button => {
      button.addEventListener('click', () => {
        const data = serviceData[button.dataset.serviceDetail];
        if (!data) return;

        title.textContent = data.title;
        content.replaceChildren();

        const intro = document.createElement('p');
        intro.textContent = data.intro;
        content.append(intro);
        appendList(content, 'Beneficios', data.benefits);
        appendList(content, 'Alcance posible', data.scope);

        const note = document.createElement('p');
        const strong = document.createElement('strong');
        strong.textContent = 'Nota: ';
        note.append(strong, 'el alcance definitivo, la normativa aplicable y los entregables se establecen en la propuesta técnica de cada proyecto.');
        content.append(note);

        const quoteButton = qs('[data-open-quote]', dialog);
        if (quoteButton) quoteButton.dataset.quoteService = data.title;
        openDialog(dialog, button);
      });
    });

    qsa('[data-dialog-close]', dialog).forEach(button => {
      button.addEventListener('click', () => closeDialog(dialog));
    });

    dialog.addEventListener('click', event => {
      if (event.target === dialog) closeDialog(dialog);
    });
    dialog.addEventListener('close', updateBodyDialogState);
  };

  const initMap = () => {
    const placeholder = qs('[data-map-placeholder]');
    const button = qs('[data-load-map]', placeholder || document);
    if (!placeholder || !button) return;

    button.addEventListener('click', () => {
      const iframe = document.createElement('iframe');
      iframe.className = 'map-frame';
      iframe.title = 'Ubicación aproximada de AIVG S.A.S. en Teusaquillo, Bogotá D.C.';
      iframe.loading = 'lazy';
      iframe.referrerPolicy = 'no-referrer-when-downgrade';
      iframe.src = 'https://www.google.com/maps?q=Carrera%2037%20No.%2025B-59%2C%20Bogot%C3%A1%20D.C.&output=embed';
      placeholder.replaceWith(iframe);
    }, { once: true });
  };

  const initPrivacyNotice = () => {
    const banner = qs('#privacy-notice');
    const accept = qs('#accept-privacy-notice');
    if (!banner || !accept) return;

    let accepted = false;
    try {
      accepted = localStorage.getItem('aivgPrivacyNotice') === 'accepted';
    } catch (_) {
      accepted = false;
    }
    banner.hidden = accepted;

    accept.addEventListener('click', () => {
      try {
        localStorage.setItem('aivgPrivacyNotice', 'accepted');
      } catch (_) {
        // El sitio continúa funcionando aun cuando el almacenamiento esté bloqueado.
      }
      banner.hidden = true;
    });
  };

  const initYear = () => {
    qsa('[data-current-year]').forEach(element => {
      element.textContent = String(new Date().getFullYear());
    });
  };

  const init = () => {
    setHeaderState();
    window.addEventListener('scroll', setHeaderState, { passive: true });
    initHeader();
    initReveals();
    initCounters();
    initQuoteDialog();
    initServiceDialog();
    initMap();
    initPrivacyNotice();
    initYear();
  };

  if (document.readyState === 'loading') {
    document.addEventListener('DOMContentLoaded', init, { once: true });
  } else {
    init();
  }
})();
