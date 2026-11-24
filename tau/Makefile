MSU_MODEL = $(shell envsubst < msu_model)

QWEN4B = qwen3-4b-instruct
RUADAPT = ruadapt-qwen3-4b
QWEN35 = qwen35moe35b
QWEN235B = Qwen3-235B-A22B-Instruct-2507
QWEN36 = qwen36_27b
QWEN38 = qwen38_27b
QWEN36FLASH = qwen36_27b_flash

MODELS = $(QWEN4B) $(RUADAPT) $(QWEN35) $(QWEN235B) $(QWEN36) $(QWEN38) $(QWEN36FLASH)

prepare:
ifndef BASE_URL
	@echo "Please export BASE_URL first"
	false
endif
ifdef BASE_URL
	@echo "Preparing tau repository..."
	git submodule update --init tau2-bench
	cd tau2-bench && uv sync
	cp .env.example tau2-bench/.env
	@echo "Configuring models..."
	sed 's|^  }$$|  },\n$(MSU_MODEL)|' tau2-bench/.venv/lib/python3.12/site-packages/litellm/llms/openai_like/providers.json --in-place
	sed '123s/response/return 1\n    response/' tau2-bench/src/tau2/utils/llm_utils.py --in-place
	@echo "Done. Please add API key to tau2-bench/.env"
endif

$(MODELS):
	for domain in airline retail telecom banking_knowledge ; do \
		cd tau2-bench && . .venv/bin/activate					\
		&& tau2 run --agent-llm msu/$@							\
			--user-llm msu/$(QWEN36)							\
			--domain $$domain									\
			--max-retries 0										\
			--max-concurrency 10 ;								\
	done

eval_all: $(MODELS)

clean:
	cd tau2-bench && make clean

.PHONY: prepare eval_all clean $(MODELS)
