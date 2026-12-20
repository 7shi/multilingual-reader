MODELS = plamo-3-translate-0.8b plamo-3-translate-2b plamo-3-translate-8b plamo-3-translate-31b \
		 gemma4-e2b gemma4-e4b gemma4-12b gemma4-26b gemma4-31b \
		 qwen3.8-flash-next ornith-1.5-35b qwen3.6-35b inkling-2-mini qwen4-35b ling-3.2-air \
		 gpt-6-luna gpt-6-astra gemini-4-argon gemini-3.8-flash haiku-5.5 muse-ember-1.1 deepseek-v4.1-flash-1214 mistral-5-nano mistral-5-flash muse-glimmer-1.5

.PHONY: all langcheck $(MODELS)

all: $(MODELS)

$(MODELS):
	$(MAKE) -C $@

langcheck: $(MODELS:%=langcheck-%)

langcheck-%:
	$(MAKE) -C $* langcheck
