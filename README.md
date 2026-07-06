/* â”€â”€ Hamburger â”€â”€ */
    const hamburger  = document.getElementById('hamburger');
    const closeMenu  = document.getElementById('closeMenu');
    const mobileMenu = document.getElementById('mobileMenu');

    if(hamburger) hamburger.addEventListener('click', () => mobileMenu.classList.add('is-open'));
    if(closeMenu) closeMenu.addEventListener('click', () => mobileMenu.classList.remove('is-open'));
    if(mobileMenu) mobileMenu.querySelectorAll('a').forEach(a =>
      a.addEventListener('click', () => mobileMenu.classList.remove('is-open'))
    );

    /* â”€â”€ Sticky nav con clase â”€â”€ */
    const mainNav = document.getElementById('mainNav');
    const navLinks = document.querySelectorAll('.nav__links a, .nav__mobile a');
    const navSections = Array.from(navLinks)
      .map(link => document.querySelector(link.getAttribute('href')))
      .filter(Boolean);

    const setActiveNavLink = () => {
      const navOffset = mainNav ? mainNav.offsetHeight + 90 : 160;
      let currentSection = navSections[0];

      navSections.forEach(section => {
        if (window.scrollY >= section.offsetTop - navOffset) {
          currentSection = section;
        }
      });

      navLinks.forEach(link => {
        link.classList.toggle('is-active', link.getAttribute('href') === `#${currentSection.id}`);
      });
    };

    const onScroll = () => {
      if(mainNav) mainNav.classList.toggle('scrolled', window.scrollY > 40);
      if(scrollTopBtn) scrollTopBtn.classList.toggle('visible', window.scrollY > 400);
      setActiveNavLink();
    };
    window.addEventListener('scroll', onScroll, { passive: true });
    setActiveNavLink();

    /* â”€â”€ Scroll to top â”€â”€ */
    const scrollTopBtn = document.getElementById('scrollTop');
    if(scrollTopBtn) scrollTopBtn.addEventListener('click', () => window.scrollTo({ top: 0, behavior: 'smooth' }));

    /* â”€â”€ on scroll (Intersection Observer) â”€â”€ */
    const animatedSections = document.querySelectorAll('section:not(.hero):not(.steps)');
    animatedSections.forEach(section => section.classList.add('section-reveal'));

    document.querySelectorAll('.mf-col, .step-card, .specs-card, .faq-item').forEach((item, index) => {
      item.style.setProperty('--reveal-order', index % 4);
    });

    const revealEls = document.querySelectorAll('.reveal, .reveal-left, .reveal-right, .reveal-up, .tech-card, .section-reveal');
    const observer = new IntersectionObserver((entries) => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          entry.target.classList.add('is-visible');
          observer.unobserve(entry.target);
        }
      });
    }, { threshold: 0.14, rootMargin: '0px 0px -8% 0px' });

    revealEls.forEach(el => observer.observe(el));

    /* â”€â”€ Tech lines: animación draw-on al cargar â”€â”€ */
    document.querySelectorAll('.tl-path, .tl-bracket').forEach((path, i) => {
      try {
        const len = Math.ceil(path.getTotalLength()) + 10;
        path.style.strokeDasharray = len;
        path.style.strokeDashoffset = len;
        setTimeout(() => {
          path.style.transition = `stroke-dashoffset 1.1s cubic-bezier(0.4,0,0.2,1)`;
          path.style.strokeDashoffset = '0';
        }, 150 + i * 200);
      } catch(e) {}
    });

    /* Dots y nodes aparecen después de que las líneas se dibujan */
    document.querySelectorAll('.tl-dot, .tl-dot-sm, .tl-node').forEach((el, i) => {
      el.style.opacity = '0';
      setTimeout(() => {
        el.style.transition = 'opacity 0.5s ease';
        el.style.opacity = el.classList.contains('tl-dot') ? '0.55'
                         : el.classList.contains('tl-node') ? '0.42' : '0.32';
      }, 900 + i * 80);
    });

    /* â”€â”€ Carousel System â”€â”€ */
    const carousels = document.querySelectorAll('.models__carousel-wrapper');
    carousels.forEach(wrapper => {
      const track = wrapper.querySelector('.models__carousel-track');
      const btnPrev = wrapper.querySelector('.prev-btn');
      const btnNext = wrapper.querySelector('.next-btn');
      const slides = track.querySelectorAll('.model-card');
      const totalSlides = slides.length;
      let currentIndex = 0;

      if(track && btnPrev && btnNext) {
        btnNext.addEventListener('click', () => {
          currentIndex = (currentIndex + 1) % totalSlides;
          track.style.transform = `translateX(-${currentIndex * 100}%)`;
        });
        btnPrev.addEventListener('click', () => {
          currentIndex = (currentIndex - 1 + totalSlides) % totalSlides;
          track.style.transform = `translateX(-${currentIndex * 100}%)`;
        });
      }
    });

    /* â”€â”€ Acordeón de Preguntas Frecuentes â”€â”€ */
    const faqBtns = document.querySelectorAll('.faq-item__btn');
    faqBtns.forEach(btn => {
      btn.addEventListener('click', () => {
        const item = btn.parentElement;
        const isActive = item.classList.contains('active');
        
        // Cierra todos los demás
        document.querySelectorAll('.faq-item').forEach(i => {
          i.classList.remove('active');
        });
        
        // Si no estaba activo, lo abre
        if (!isActive) {
          item.classList.add('active');
        }
      });
    });

    /* â”€â”€ Lógica de fragmentación de video con efecto Hover (3 Pasos) â”€â”€ */
    function setupHoverVideoLoop(cardId, vidId, startTime, endTime) {
      const card = document.getElementById(cardId);
      const vid = document.getElementById(vidId);
      if (!card || !vid) return;
      
      let isHovering = false;
      const wrap = vid.closest('.step-card__img-wrap');

      // Capturar exactamente el fotograma inicial como fondo estático
      const captureFrame = () => {
        if (vid.videoWidth === 0) return;
        const canvas = document.createElement('canvas');
        canvas.width = vid.videoWidth;
        canvas.height = vid.videoHeight;
        const ctx = canvas.getContext('2d');
        ctx.drawImage(vid, 0, 0, canvas.width, canvas.height);
        const img = wrap ? wrap.querySelector('img.step-card__img') : null;
        if (img) {
          img.src = canvas.toDataURL('image/jpeg', 0.95);
        } else if (wrap) {
          wrap.style.backgroundImage = `url(${canvas.toDataURL('image/jpeg', 0.95)})`;
        }
      };

      // Cuando el video termine de posicionarse en el startTime, extraemos la imagen
      vid.addEventListener('seeked', function onSeeked() {
        if (!isHovering) { // Solo si no pasaron el mouse todavía
          captureFrame();
        }
        vid.removeEventListener('seeked', onSeeked);
      });
      
      // Mover el video a su tiempo de inicio (esto dispara el evento 'seeked')
      vid.currentTime = startTime;
      
      function checkTime() {
        if (!isHovering) return; // Detener chequeo si ya no está el mouse

        if (vid.currentTime >= endTime) {
          vid.style.opacity = '0'; // Ocultar para tapar el parpadeo
          vid.pause(); 
          vid.currentTime = startTime;
          setTimeout(() => {
            if (isHovering) {
              vid.play();
              vid.style.opacity = '1';
            }
          }, 40);
        }
        requestAnimationFrame(checkTime);
      }
      
      card.addEventListener('mouseenter', () => {
        isHovering = true;
        vid.currentTime = startTime;
        vid.play();
        vid.style.opacity = '1';
        requestAnimationFrame(checkTime);
      });

      card.addEventListener('mouseleave', () => {
        isHovering = false;
        vid.pause();
        vid.style.opacity = '0'; // Vuelve a mostrar la imagen estática del fondo (capturada exacto)
      });
      // Fallback a prueba de fallos para Safari/iOS: Tocar para reproducir
      card.addEventListener('touchstart', () => {
        if (window.innerWidth <= 768) {
          isHovering = true;
          vid.currentTime = startTime;
          let playPromise = vid.play();
          if (playPromise !== undefined) {
             playPromise.catch(e => console.log("Auto-play prevented"));
          }
          vid.style.opacity = '1';
          requestAnimationFrame(checkTime);
        }
      });
      
      card.addEventListener('touchend', () => {
        if (window.innerWidth <= 768) {
          isHovering = false;
          vid.pause();
          vid.style.opacity = '0';
        }
      });

      
      // Soporte para Celulares: Auto-play cuando la tarjeta est visible en pantalla
      if ('IntersectionObserver' in window) {
        const observer = new IntersectionObserver((entries) => {
          entries.forEach(entry => {
            // Solo activar por scroll en celulares, en compu mantenemos el hover
            if (window.innerWidth <= 768) {
              if (entry.isIntersecting) {
                isHovering = true;
                vid.currentTime = startTime;
                vid.play();
                vid.style.opacity = '1';
                requestAnimationFrame(checkTime);
              } else {
                isHovering = false;
                vid.pause();
                vid.style.opacity = '0';
              }
            }
          });
        }, { threshold: 0.5 });
        observer.observe(card);
      }
    }

    // Paso 1: Agua
    setupHoverVideoLoop('card-paso1', 'vid-paso1', 1.1, 3.9);
    // Paso 2: Café molido
    setupHoverVideoLoop('card-paso2', 'vid-paso2', 4.15, 7.3);
    // Paso 3: Café líquido/listo
    setupHoverVideoLoop('card-paso3', 'vid-paso3', 7.55, 9.8);

// --- CONTEXT CAROUSEL LOGIC ---
const ctxSlides = document.querySelectorAll('.context-slide');
const ctxDots = document.querySelectorAll('.context-dot');
const ctxPrev = document.getElementById('ctxPrev');
const ctxNext = document.getElementById('ctxNext');
let currentCtx = 0;
let ctxInterval;

function showCtx(index) {
  if (!ctxSlides.length) return;
  ctxSlides.forEach(s => s.classList.remove('active'));
  ctxDots.forEach(d => d.classList.remove('active'));
  
  currentCtx = (index + ctxSlides.length) % ctxSlides.length;
  
  ctxSlides[currentCtx].classList.add('active');
  ctxDots[currentCtx].classList.add('active');
}

function nextCtx() { showCtx(currentCtx + 1); }
function prevCtx() { showCtx(currentCtx - 1); }

if (ctxPrev && ctxNext) {
  ctxNext.addEventListener('click', () => { nextCtx(); resetCtxTimer(); });
  ctxPrev.addEventListener('click', () => { prevCtx(); resetCtxTimer(); });
  
  ctxDots.forEach(dot => {
    dot.addEventListener('click', (e) => {
      showCtx(parseInt(e.target.dataset.index));
      resetCtxTimer();
    });
  });
  
  function resetCtxTimer() {
    clearInterval(ctxInterval);
    ctxInterval = setInterval(nextCtx, 5000);
  }
  
  resetCtxTimer(); // Start autoplay
}

    /* ── Color Picker Logic ── */
    const colorBtns = document.querySelectorAll('.color-btn');
    const colorImgs = document.querySelectorAll('.color-img');

    if (colorBtns.length > 0) {
      colorBtns.forEach(btn => {
        btn.addEventListener('click', () => {
          const targetColor = btn.getAttribute('data-target');
          
          // Update Buttons
          colorBtns.forEach(b => b.classList.remove('active'));
          btn.classList.add('active');
          
          // Update Images
          colorImgs.forEach(img => {
            if(img.getAttribute('data-color') === targetColor) {
              img.classList.add('active');
            } else {
              img.classList.remove('active');
            }
          });
        });
      });
    }

// --- INTERACTIVE HOTSPOTS ---
const hotspots = document.querySelectorAll('.hotspot-dot');
const hsListItems = document.querySelectorAll('.hotspot-list-item');
const hsContents = document.querySelectorAll('.hotspot-content');

function activateHotspot(targetId) {
  if(!targetId) return;
  hotspots.forEach(d => d.classList.remove('active'));
  hsListItems.forEach(i => i.classList.remove('active'));
  hsContents.forEach(c => c.classList.remove('active'));

  const dot = document.querySelector(`.hotspot-dot[data-target="${targetId}"]`);
  const item = document.querySelector(`.hotspot-list-item[data-target="${targetId}"]`);
  const content = document.getElementById(`hs-info-${targetId}`);

  if(dot) dot.classList.add('active');
  if(item) item.classList.add('active');
  if(content) content.classList.add('active');
}

hotspots.forEach(dot => {
  dot.addEventListener('mouseenter', () => activateHotspot(dot.getAttribute('data-target')));
  dot.addEventListener('click', () => activateHotspot(dot.getAttribute('data-target')));
});

hsListItems.forEach(item => {
  item.addEventListener('mouseenter', () => activateHotspot(item.getAttribute('data-target')));
  item.addEventListener('click', () => activateHotspot(item.getAttribute('data-target')));
});

// --- ACCESSORIES COVERFLOW ---
const accCoverflow = document.querySelector('.acc-coverflow');

if (accCoverflow) {
  const accCards = Array.from(accCoverflow.querySelectorAll('.acc-card'));
  const accPrev = accCoverflow.querySelector('.acc-coverflow__btn--prev');
  const accNext = accCoverflow.querySelector('.acc-coverflow__btn--next');
  const accDotsWrap = accCoverflow.querySelector('.acc-coverflow__dots');
  let accIndex = Math.floor(accCards.length / 2);
  let accTimer;
  let dragStartX = 0;
  let isDragging = false;

  const getCircularDistance = (cardIndex) => {
    const total = accCards.length;
    let distance = cardIndex - accIndex;
    if (distance > total / 2) distance -= total;
    if (distance < -total / 2) distance += total;
    return distance;
  };

  const renderAccCoverflow = () => {
    accCards.forEach((card, cardIndex) => {
      const distance = getCircularDistance(cardIndex);
      card.classList.remove('is-active', 'is-prev', 'is-next', 'is-far-prev', 'is-far-next');
      card.setAttribute('aria-hidden', distance === 0 ? 'false' : 'true');

      if (distance === 0) card.classList.add('is-active');
      else if (distance === -1) card.classList.add('is-prev');
      else if (distance === 1) card.classList.add('is-next');
      else if (distance < 0) card.classList.add('is-far-prev');
      else card.classList.add('is-far-next');
    });

    if (accDotsWrap) {
      accDotsWrap.querySelectorAll('.acc-coverflow__dot').forEach((dot, dotIndex) => {
        dot.classList.toggle('is-active', dotIndex === accIndex);
        dot.setAttribute('aria-current', dotIndex === accIndex ? 'true' : 'false');
      });
    }
  };

  const goToAcc = (nextIndex) => {
    accIndex = (nextIndex + accCards.length) % accCards.length;
    renderAccCoverflow();
  };

  const restartAccTimer = () => {
    clearInterval(accTimer);
    accTimer = setInterval(() => goToAcc(accIndex + 1), 3800);
  };

  if (accDotsWrap) {
    accCards.forEach((card, cardIndex) => {
      const dot = document.createElement('button');
      dot.type = 'button';
      dot.className = 'acc-coverflow__dot';
      dot.setAttribute('aria-label', `Ver ${card.querySelector('.acc-card__title')?.textContent || 'accesorio'}`);
      dot.addEventListener('click', () => {
        goToAcc(cardIndex);
        restartAccTimer();
      });
      accDotsWrap.appendChild(dot);
    });
  }

  accCards.forEach((card, cardIndex) => {
    card.addEventListener('click', () => {
      if (cardIndex !== accIndex) {
        goToAcc(cardIndex);
        restartAccTimer();
      }
    });
  });

  if (accPrev) accPrev.addEventListener('click', () => {
    goToAcc(accIndex - 1);
    restartAccTimer();
  });

  if (accNext) accNext.addEventListener('click', () => {
    goToAcc(accIndex + 1);
    restartAccTimer();
  });

  accCoverflow.addEventListener('keydown', (event) => {
    if (event.key === 'ArrowLeft') {
      goToAcc(accIndex - 1);
      restartAccTimer();
    }
    if (event.key === 'ArrowRight') {
      goToAcc(accIndex + 1);
      restartAccTimer();
    }
  });

  accCoverflow.addEventListener('pointerdown', (event) => {
    dragStartX = event.clientX;
    isDragging = true;
  });

  accCoverflow.addEventListener('pointerup', (event) => {
    if (!isDragging) return;
    const deltaX = event.clientX - dragStartX;
    isDragging = false;

    if (Math.abs(deltaX) > 45) {
      goToAcc(accIndex + (deltaX < 0 ? 1 : -1));
      restartAccTimer();
    }
  });

  accCoverflow.addEventListener('pointercancel', () => {
    isDragging = false;
  });

  accCoverflow.addEventListener('mouseenter', () => clearInterval(accTimer));
  accCoverflow.addEventListener('mouseleave', restartAccTimer);

  accCoverflow.setAttribute('tabindex', '0');
  renderAccCoverflow();
  restartAccTimer();
}
